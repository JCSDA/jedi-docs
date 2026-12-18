.. _ObsErrorFactorConventional:

ObsErrorFactorConventional
---------------------------------------------------------------------------------------------------------------------------------

This obsFunction computes an observation error inflation factor for vertically dense observation
profiles, following the NCEP GDAS observer code (subroutine :code:`errormod` in :code:`qcmod.f90`).
When several observations of a profile fall close together in pressure, their errors are inflated
so that they do not dominate the analysis. It is used in NCEP GDAS for temperature, moisture and
winds from conventional observations (e.g. radiosondes, aircraft ascent/descent profiles, VAD winds)
and some satellite retrievals.

Algorithm
~~~~~~~~~

All pressures are in Pa. For each observation at pressure :math:`p_o`:

1. Find the model layer containing the observation, with model pressure :math:`p_m` at its lower
   level and thickness :math:`\Delta p_m`.
2. Compute the inflation window

   .. math::

      w = \min\left(\max\left(\tfrac{1}{2}\Delta p_m,\ f\,p_m\right),\ \frac{g\,\Delta z}{R_d\,T}\,p_o\right)

   where :math:`f` is :code:`pressure fraction`, :math:`\Delta z` is :code:`height interval` and
   :math:`T` is :code:`reference temperature`. The last term is the pressure thickness of a layer
   :math:`\Delta z` deep in an isothermal atmosphere at temperature :math:`T`.
3. Find the nearest usable observation above and below in the same profile. Their pressure spacings
   :math:`\Delta p_{above}` and :math:`\Delta p_{below}` are used if smaller than :math:`w`
   (and, if :code:`distance threshold` is set, if the two observations are horizontally closer
   than the threshold); otherwise :math:`w` is used.
4. The inflation factor is

   .. math::

      \text{factor} = \sqrt{\frac{2\,w}{\Delta p_{above} + \Delta p_{below}}}

   so an isolated observation gets 1 and closely spaced observations get values greater than 1.

   The total spacing :math:`\Delta p_{above} + \Delta p_{below}` is floored at :math:`10^{-3}` Pa,
   so the factor stays finite when the neighbours above and below are at the same pressure as the
   observation. The largest possible factor is then :math:`\sqrt{2000\,w}`, which depends on the
   window (about 1,400 for :math:`w = 1000` Pa), and such an observation gets negligible weight.

Only observations selected by :code:`test QCflag` and :code:`test QCthreshold` are used, both as
the observation being inflated and as neighbours.

Required input parameter:
~~~~~~~~~~~~~~~~~~~~~~~~~

inflate variables
  Variables whose errors are inflated. Multiple variables are allowed when the obsFunction is
  used on its own (e.g. in a :code:`test_ObsFunction.x` test). In a filter, it must contain
  the same variable as :code:`filter variables`, so only one variable per filter.

Optional input parameters:
~~~~~~~~~~~~~~~~~~~~~~~~~~

test QCflag
  Group holding the QC flags used to select observations. Default is :code:`QCflagsData`
  (flags from prior filters; only passed observations are used). Use :code:`PreQC` for the
  QC flags provided in the JEDI_GDAS observation files.

test QCthreshold
  Only used with :code:`test QCflag: PreQC`. Observations with PreQC flags less than or equal
  to this value are used. Default is 3. In GSI, the threshold is 7 if :code:`noiqc` is true and
  3 otherwise.

distance threshold
  Horizontal (great-circle) distance in m. A neighbouring observation farther away than this is
  not used for the spacing. Values less than or equal to 0 disable the check. Default is 0.

height interval
  Layer depth in m that caps the inflation window (see the algorithm). Default is 500.

reference temperature
  Isothermal temperature in K used to convert :code:`height interval` to a pressure thickness.
  Default is 273.

pressure fraction
  Fraction of the model pressure used as a lower bound on the inflation window. Default is 0.02.

pressure
  Variable holding the observed pressure in Pa. Default is :code:`ObsValue/pressure`.

The defaults of :code:`height interval`, :code:`reference temperature` and
:code:`pressure fraction` reproduce GSI.

Example configurations:
~~~~~~~~~~~~~~~~~~~~~~~

Inflate the observation errors of specific humidity using the PreQC flags:

.. code-block:: yaml

  - filter: BlackList
    filter variables:
    - name: specificHumidity
    action:
      name: inflate error
      inflation variable:
        name: ObsFunction/ObsErrorFactorConventional
        options:
          test QCflag: PreQC
          inflate variables: [specificHumidity]

Aircraft profiles, using the filter QC flags and ignoring neighbours more than 60 km apart:

.. code-block:: yaml

  - filter: BlackList
    filter variables:
    - name: airTemperature
    action:
      name: inflate error
      inflation variable:
        name: ObsFunction/ObsErrorFactorConventional
        options:
          inflate variables: [airTemperature]
          pressure: MetaData/pressure
          distance threshold: 60000.0

Note: this obsFunction requires the observations to be grouped into profiles, each sorted by
pressure in descending order (from bottom to top). The following example groups the observations
by :code:`stationIdentification` and :code:`dateTime` and sorts each profile by descending
:code:`pressure`:

.. code-block:: yaml

  - obs operator:
      name: VertInterp
    obs space:
      name: test
      obsdatain:
        engine:
          type: H5File
          obsfile: testdata
        obsgrouping:
          group variables: ["stationIdentification", "dateTime"]  # identify each profile
          sort variable: "pressure"
          sort order: "descending"
