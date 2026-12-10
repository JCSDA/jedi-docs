.. _SABER_intro:

Introduction to SABER Error Covariance Model
============================================

The **B** matrix is generally modeled as a series of linear operators,
represented in SABER by "SABER blocks". Such blocks, even if they come from
different components of SABER, are often interoperable. The full series of
blocks (linear operators) used in a model for **B** is referred to as a
"block-chain".

A block-chain is composed of a central block surrounded, symmetrically, by a
'backward' AKA 'adjoint' outer block chain on the right and a 'forward' AKA
'tangent linear' outer block chain on the left. The forward and backward outer
block-chains are always mirrored images of each other as shown in
:numref:`blockchainfig`. When reading a block-chain in a YAML configuration,
saber blocks are listed from top-to-bottom in the 'forward' order, but are first
applied to an incoming model increment in the backwards (bottom-to-top) order.

.. _blockchainfig:
.. figure:: fig/figure_saber_blocks_2.jpg
   :scale: 20%
   :align: center

   An outline of a SABER block-chain.

The **B** matrix can be modeled in one of several ways, depending on the needs
of the user. SABER has options for setting up parametric, ensemble, or hybrid
background error covariances. A parametric **B**, sometimes called a "static"
**B** in the literature, could be a model which does not evolve with time or a
model that introduces some flow-dependence through dependence on the background
state. An ensemble **B** uses an ensemble of forecasts to update/evolve the
background error in time. A hybrid **B** combines a set of parametric and ensemble
models using a weighted sum.


Theoretical background
----------------------

In variational data assimilation (VAR), the background error covariance matrix
**B** plays an important role in calculating the analysis (i.e., the best guess
for the present state given a set of observations). For a linear observation
operator :math:`\textbf{H}`, the analysis :math:`\textbf{x}^a` is the sum of
the background state :math:`\textbf{x}^b` and an update increment
:math:`\delta \textbf{x}`

.. math::
  :label: eq-inc
    
   \delta \textbf{x} = \textbf{B}\textbf{H}^T (\textbf{R} + \textbf{H}\textbf{B}\textbf{H}^T)^{-1} (\textbf{y}^o - H(\textbf{x}^b)),
  
where :math:`\textbf{y}^o` is a set of observations.

Conceptually, the **B** matrix contains the covariations in the errors between
all pairs of elements in the background state vector (:math:`\textbf{x}^b`).
So, if a state vector has :math:`N = 10^9` entries, the full **B** matrix will
have :math:`N^2 = 10^{18}` entries. Storing a matrix of this size in memory is
computationally prohibitive, so instead most algorithms implement **B** as a
matrix-like operator which modifies an increment vector.

A conceptual obstacle to understanding the **B** matrix is that, in a standard
frequentist notion, a covariation between a pair of variables is calculated
through a sum over some number of matched pairs of draws from the two variables.
But, in basic VAR there is only one :math:`\textbf{x}^b`, so there is only one
'draw' and thus no sum over which a covariation can be calculated. Thus, the
covariances stored in **B** are better interpreted in a Bayesian sense as our
'degree of belief' and represent the level of uncertainty in the background
state of the system: a larger covariance means there is a larger uncertainty
in the background state. Covariances are also responsible for spreading
information across variables.

Another important consideration to keep in mind about the **B** matrix is that
it is the covariances between *errors* in state variables. The errors
:math:`\boldsymbol{\eta}` can be defined as the difference between the "true state"
:math:`\textbf{x}^{\text{t}}` and the background state, which is our guess for the true state

.. math::

    \boldsymbol{\eta} = \textbf{x}^{\text{t}} - \textbf{x}^b,

where it is assumed that the background errors :math:`\boldsymbol{\eta}` are
unbiased. In practice, we can never actually know the true state. If we could
there wouldn't be a need to do data assimilation! But with this definition we
can define **B** (with a frequentist definition) as

.. math::
    
    \textbf{B} = \dfrac{1}{N-1} \sum^{N}_{i=1} \boldsymbol{\eta}_i \boldsymbol{\eta}_i^{T}

where :math:`i` represents a member in an ensemble of :math:`N` appropriate 'guesses' (or forecasts)
:math:`\textbf{x}^b_i` for one specific true state. Since the scalar covariance is a commutative
operation (i.e., :math:`\text{Cov}(A,B) = \text{Cov}(B,A)`), **B** will be a symmetric matrix (see
:cite:`Bannister2008Pt1` for more details).

The block chain model
^^^^^^^^^^^^^^^^^^^^^

Mathematically, a covariance matrix can be factored into a correlation part **C** and a variance
part :math:`\boldsymbol{\Sigma}^2`.

.. math::

    \textbf{B} = \boldsymbol{\Sigma} \textbf{C} \boldsymbol{\Sigma}

The correlation matrix **C**, in general, is non-diagonal as there could be error correlations between any pair
of state variables. :math:`\boldsymbol{\Sigma}`, however, is a diagonal matrix with the standard deviations in
the errors of each variable along the diagonal.

Generally, it is convenient to work in the eigenrepresentation, a basis in which the error correlations/covariances have
been block diagonalized. This can be accomplished with a unitary transformation :math:`\textbf{V}` which will transform
both the variables and the **B** matrix from the 'model representation' to the eigenrepresentation (indicated with the
hats):

.. math::
    
    \begin{cases}
    \hat{x}  = \textbf{V}^T x \\
    \hat{\textbf{B}} = \textbf{V}^T \textbf{B} \textbf{V}
    \end{cases}

Additionally, a balance operator **K**, a linear transformation which enforces
physical constraints (such as hydrostatic and/or geostrophic balance) can be included
in the model for **B** :cite:`Bannister2008Pt1`. An interpolation operator,
**T**, also may be included to transform from the grid used for modeling **B** to the
model grid. This will make a general model for **B** a series of matrix-like
multiplication operations. An example of this form of operations is:

.. math::
  :label: eq-modelB
  
  \textbf{B} = \textbf{TVK} \boldsymbol{\Sigma} \textbf{C} \boldsymbol{\Sigma} \textbf{K}^T \textbf{V}^T \textbf{T}^T

In SABER, the central block **C** will be present in all block chains (even if
it is simply the identity matrix). All the other matrices are referred to as
outer blocks, and their transposes are called adjoints (AD).

In the calculation of the analysis increment (see Eq. :eq:`eq-inc`), **B** is
applied at the front of the expression for the increment vector. In the block
chain model, this matrix multiplication is implemented as the application, from
right to left, of the series of blocks in Eq. :eq:`eq-modelB`. So, first the
adjoints of the outer blocks are applied in reverse order. Next, the central
block, which is considered to be auto-adjoint, is applied. Then, the direct
outer blocks are applied in forward order (indicated as TL: tangent linear):

.. image:: fig/figure_saber_blocks_2.jpg
   :align: center
   :scale: 20%


.. _blockchain-intro:

Block chain specification
^^^^^^^^^^^^^^^^^^^^^^^^^

A SABER block encapsulates a linear operator -- which can represent a covariance,
transformation, localization, etc. matrix -- that is part of the block chain
described above (see Eq. :eq:`eq-modelB`).

The list of available blocks for constructing a block chain in SABER can be found
in :ref:`SABER blocks <SABER_blocks>`.

A simple model for the background covariance is a **B** that is constant in time
which, in SABER, is an example of a parametric **B**. Sometimes referred to
as a "static" **B** in the literature, a parametric **B** could be a fully
static model that does not evolve with time or a model that introduces some flow-dependence
through dependence on the background state. The implementation of a parametric **B**
will directly match the expression in Eq. :eq:`eq-modelB`. Alternatively, **B**
could be modeled with the statistics from an ensemble of forecasts. An ensemble **B** will allow
the background covariances to evolve in time (sometimes referred to as 'flow-dependence' or
the 'errors-of-the-day'). Finally, the parametric and ensemble models can be combined into
a hybrid **B** using a weighted sum. These models are described in the following sections.

Parametric (Static) **B**
-------------------------

To setup a model for a parametric **B**, a user must specify their desired sequence of SABER blocks 
in the yaml configuration file for their experiment following this general outline:

  .. code-block:: yaml

    covariance model: SABER
    saber central block:
      saber block name: <central block name>
      ...
    saber outer blocks:
    - saber block name: <outer block 1>
      ...
    ...
    - saber block name: <outer block N>
      ...

Each covariance model should have at least a central block, and may or may not
have outer blocks. Thus, the simplest SABER covariance model is just the
Identity matrix:

.. code-block:: yaml

  covariance model: SABER
  saber central block: 
    saber block name: ID

.. note::

  A block chain yaml configuration (like the ones above) should be read from
  bottom-to-top to see the order in which each block will be applied to an
  incoming analysis increment.

Ensemble **B**
--------------

An ensemble **B** model (:math:`\textbf{P}^f_{ens}`) includes a matrix generated
from the ensemble members :math:`\textbf{B}_{\text{ens}}` and a localization
matrix :math:`\boldsymbol{\mathcal{L}}` which is applied in an element-wise
multiplication (a Schur product) to :math:`\textbf{B}_{\text{ens}}` to remove
spurious covariances between distantly separated grid points :cite:`Lorenc2003`:

.. math::
  :label: eq-ensB

    \textbf{P}^f_{ens} = \boldsymbol{\mathcal{L}} \circ \textbf{B}_{\text{ens}}.


The setup for a localization matrix is similar to the setup for the parametric
**B** (described in the previous section) since the computational implementation
of :math:`\boldsymbol{\mathcal{L}}` and a parametric **B** are identical.
Both are setup as block chains, but the key difference for a localization setup
is the addition of the :code:`localization` heading in the localization block chain:

  .. code-block:: yaml

    localization:
      saber central block:
        saber block name: <central block for localization>
        ...
      saber outer blocks:
      - saber block name: <outer block for localization>
        ...
      ...

Note that, if no localization is specified, the raw :math:`\textbf{B}_{\text{ens}}`
is used directly as the central block, so just specifying the outer block

  .. code-block:: yaml

      saber outer blocks:
      - saber block name: <outer block for localization>
        ...
      ...

is equivalent to specifying a 'localization' which is a matrix of all ones leading to

.. math::
  :label: eq-ensB-noLoc

    \textbf{P}^f_{ens} = \mathbf{T}\textbf{B}_{\text{ens}}\mathbf{T}^T,

i.e. no localization at all, with :math:`\mathbf{T}` representing the ``<outer block for localization>`` in the yaml snippets above.

When setting up an ensemble model, this configuration of the localization (above) will form the central
block inside the full ensemble block chain:

  .. code-block:: yaml

    covariance model: SABER
    covariance type: ensemble
    ensemble:
      ... # ensemble configuration goes here
    localization:
      saber central block: # 'inner' central block
        saber block name: <central block for localization>
        ...
      saber outer blocks: # 'inner' outer block chain
      - saber block name: <outer block for localization>
      ...
    saber outer blocks: # 'outer' outer block chain
    - saber block name: <outer block for ensemble>
      ...
    ...

.. note::

  SABER ensemble covariances support reading either raw ensembles or ensemble perturbations. The
  :code:`ensemble:` key in the yaml above must be used when reading in raw ensembles. To read in
  ensemble perturbations use the key :code:`ensemble pert:`. All the options to describe the
  ensemble are explained in :ref:`Reading the ensemble <SABER_reading_ensembles>` below.

This nesting of block chains can make it difficult to keep track of all the SABER blocks
used to make up a covariance model. In this general case (shown above) of an ensemble
covariance model, there is an 'inner' central block plus associated outer block chain
which set up the localization **and** an 'outer' central block plus associated outer
block chain (which, for example, could set up an interpolation or variable change).
Here is a mathematical outline of the nested block structure:

.. math::
  :label: eq-ens-expansion

  \textbf{P}^f_{ens} = \mathbf{T} \left\lbrace \boldsymbol{\mathcal{L}} \circ \textbf{B}_{\text{ens}} \right\rbrace\mathbf{T}^T
  = \mathbf{T} \left\lbrace \left(\mathbf{V}_l\mathbf{C}_l\mathbf{V}_l^T\right) \circ \textbf{B}_{\text{ens}} \right\rbrace\mathbf{T}^T

where the outermost :math:`\mathbf{T}` block represents an interpolation and makes up
the 'outer' outer block chain, the :math:`\mathbf{V}_l` represents a variable change
and makes up the 'inner' outer block chain, and :math:`\mathbf{C}_l` is the central
block for the localization. The quantities with the :math:`l` subscript are part of
the full block chain for the localization operator :math:`\boldsymbol{\mathcal{L}}`,
and are encapsulated within the 'outer' central block in the yaml outline above.

While convoluted, especially to new users, this modularization is a powerful feature
allowing for more options and flexibility in building covariance models.

Computationally, in a variational application, the SABER ensemble localization
is mathematically applied to the residual vector at the :math:`k`-th minimization
iteration, :math:`\delta x_k`, according to the equation:

.. math::
  :label: eq-localization-application

  \left( \boldsymbol{\mathcal{L}} \circ \textbf{B}_{\text{ens}}\right) \delta x = \sum\limits^{N_e}_{m=1} e_m \circ \left\lbrace
  \boldsymbol{\mathcal{L}} \left( e_m \circ \delta x_k \right) \right\rbrace,

where :math:`e_m` is an ensemble member's deviations from the ensemble means, and
:math:`N_e` is the ensemble size.

.. note::

  With settings of :code:`covariance model: hybrid` or :code:`covariance model: ensemble` computations will
  be done by OOPS. With :code:`covariance model: SABER` computations will be done by SABER.

.. _SABER_reading_ensembles:

Reading the ensemble
^^^^^^^^^^^^^^^^^^^^

An ensemble -- either of states or of perturbations -- can be read in several places in SABER: to build an ensemble
**B** (in a variational application or in the :ref:`ErrorCovarianceToolbox`), to calibrate blocks
from an ensemble (see :ref:`calibration`) and in the :ref:`ProcessPerts` application. They all read the
ensemble with the same code, so the yaml keys described in this section are the same everywhere.
The keys are placed in the configuration of the covariance model, at the same level as
:code:`covariance type`, :code:`localization` and :code:`saber central block` (for a hybrid **B**,
this is the :code:`covariance` of the ensemble component). In :ref:`ProcessPerts` they are placed at the
top level of the yaml.

Ensemble sources
~~~~~~~~~~~~~~~~

The ensemble is described by **one** of the following forms (it is an error to give more than one):

.. list-table::
   :widths: 35 65
   :header-rows: 1

   * - Key
     - Meaning
   * - :code:`ensemble`
     - An ensemble of states. The perturbations are the states minus the ensemble mean.
   * - :code:`ensemble pert`
     - Perturbations (increments) read directly from disk and used as they are.
   * - :code:`ensemble base` + :code:`ensemble pairs`
     - Perturbations formed as the difference between two ensembles of states (useful, e.g., for the NMC method).
   * - :code:`ensemble pert on other geometry` + :code:`ensemble geometry`
     - Perturbations read from disk on a different geometry than the model geometry, see
       :ref:`below <SABER_ensemble_other_geometry>`.

The first three forms are read with the model: the content of each member (file names, dates...) is
the model-specific configuration used to read a state (:code:`ensemble`, :code:`ensemble base` and
:code:`ensemble pairs`) or an increment (:code:`ensemble pert`). Refer to the documentation of the model for these
keys. SABER only handles the :code:`members` and :code:`members from template` keys described below.

With :code:`ensemble base` and :code:`ensemble pairs`, both should describe the same number of members,
and the perturbation of member :math:`e` is :math:`\mathbf{x}^{\mathrm{base}}_e - \mathbf{x}^{\mathrm{pairs}}_e`
(but see the note on the :ref:`iterative loading <SABER_ensemble_loading>`).

Variables
~~~~~~~~~

The variables read from the ensemble are, in order of priority:

- the :code:`variables` key of the configuration of the members (in the first member of :code:`members`, or in the
  :code:`template` of :code:`members from template`), if it is present;
- otherwise the variables of the covariance (the outer variables of the block chain, or the
  :code:`input variables` of :ref:`ProcessPerts`).

For :code:`ensemble pert on other geometry`, the number of levels of each variable is set differently, see
:ref:`Ensemble on another geometry <SABER_ensemble_other_geometry>`.

.. _SABER_ensemble_members:

Members
~~~~~~~

Under each of the keys above, the members are listed in one of two ways (exactly one must be used):

- :code:`members`: an explicit list, with one configuration for each member.
- :code:`members from template`: a template configuration in which a pattern is replaced by the index of each
  member (in all the strings of the template, recursively), with the keys:

  - :code:`pattern`: (mandatory) the string to replace, for instance :code:`'%mem%'`.
  - :code:`nmembers`: (mandatory) the number of members.
  - :code:`template`: (mandatory) the configuration of a member, containing the pattern.
  - :code:`start`: (optional, default 1) the index of the first member.
  - :code:`zero padding`: (optional, default 0) the number of digits of the index, which is padded with leading zeros.
  - :code:`except`: (optional) list of indices that are skipped.

For example, the following reads the six members 1 to 3 and 5 to 7, from files named
:code:`member_001`, :code:`member_002`, etc.:

.. code-block:: yaml

  covariance model: SABER
  covariance type: ensemble
  ensemble pert:
    members from template:
      pattern: '%mem%'
      nmembers: 6
      start: 1
      zero padding: 3
      except: [4]
      template:
        date: 2010-01-01T12:00:00Z
        filepath: <path>/member_%mem%       # model-specific keys
        variables: [air_horizontal_streamfunction, air_horizontal_velocity_potential]
  localization:
    ...

.. _SABER_ensemble_loading:

Iterative ensemble loading
~~~~~~~~~~~~~~~~~~~~~~~~~~

By default the full ensemble is read at once and stored in memory. For a large ensemble, the key
:code:`iterative ensemble loading: true` can be added, at the same level as the ensemble keys. Nothing is then read
when the covariance is created. Instead, during calibration the members are read one after the other,
transformed by the inverse of the outer blocks, and used to update the statistics of the central block, as
explained in the :ref:`iterative calibration <calibration>` section. Because the members are not all available at the
same time:

- the ensemble mean is not removed when reading an ensemble of states (:code:`ensemble`). The blocks that are
  calibrated iteratively estimate the mean themselves, see the :ref:`calibration` page;
- :code:`ensemble base` and :code:`ensemble pairs` give the perturbations :math:`\mathbf{x}^{\mathrm{pairs}}_e - \mathbf{x}^{\mathrm{base}}_e`,
  which is the opposite sign to the full loading. This has no effect on covariances;
- :code:`ensemble pert on other geometry` is not supported and results in an error;
- exactly one ensemble form must be present (with the full loading, no ensemble at all is also valid and
  gives an empty ensemble).

Normalization
~~~~~~~~~~~~~

For an ensemble **B**, the perturbations are scaled by :math:`1/\sqrt{N_e - 1}`, where :math:`N_e` is the number of
members, so that :math:`\mathbf{X}\mathbf{X}^T` is the sample covariance. A different denominator can be set with
the key :code:`denominator for normalizing ensemble covariance`, at the same level as the ensemble keys. The
ensemble must have at least two members.

Hybrid **B**
------------

A hybrid **B** is a general linear combination of covariance models. An example of a
hybrid **B** with one parametric component and one ensemble component could be expressed as:

.. math::
  :label: eq-hybridB

  \textbf{B} = \alpha \textbf{B}_{s} + \beta \boldsymbol{\mathcal{L}} \circ \textbf{B}_{\text{ens}}.

This method is intended to use the strengths of each component model to minimize
the weakness of the others. To set up a hybrid **B** in SABER, all the components
of the full covariance model will be wrapped into a SABER :code:`Hybrid` central
block, unless there are outer blocks common to all individual components in which
case those outer blocks could be 'factored out' into an 'outermost' outer block
chain. See the example below which outlines a SABER hybrid covariance composed
of a static/parametric component and an ensemble component.

.. code-block:: yaml

  background error:
    covariance model: SABER
    covariance type: hybrid
    run components recursively: true
    components:
    - covariance:
        saber central block:
          saber block name: <central block for static component>
          <central block config>
        saber outer blocks:
        - saber block name: <outer block 1 for static component>
          ...
        - saber block name: <outer block N for static component>
          ...
        ...
      weight:
        value: alpha
    - covariance:
        covariance type: ensemble
        ensemble:
         ... # ensemble configuration goes here
        localization:
            saber central block:
              saber block name: <central block for localization>
              <central block config>
            saber outer blocks:
            - saber block name: <outer block for localization>
            ...
        saber outer blocks:
        - saber block name: <outer block for ensemble>
          ...
      weight:
        value: beta
    saber outer blocks: # 'outermost' outer block chain
    - saber block name: <outer block common to all components>


Under the :code:`components` heading, list each individual component
of the full hybrid model, using the dash (:code:`-`) to mark each new member to the list. Each member in
the list needs a :code:`covariance` key for specifying the specific covariance model and a :code:`weight`
key for setting the weight value (e.g., the :math:`\alpha` and :math:`\beta` in :eq:`eq-hybridB`) for
each individual component.

SABER allows for a hybrid covariance to contain more than two components (equivalent to adding terms in
:eq:`eq-hybridB`). Simply add more members to the list under :code:`components:`, specifying a
:code:`covariance` and :code:`weight` for each member. An arbitrary number of components can be included.

.. note::

  With settings of :code:`covariance model: hybrid` or :code:`covariance model: ensemble` computations will
  be done by OOPS. With :code:`covariance model: SABER` computations will be done by SABER.

Geometries used in SABER covariances
------------------------------------

When used as part of the Variational application, increments input to SABER (and any other implementation
of ErrorCovariance) are at the inner loop Geometry, and backgrounds are at the outer loop Geometry. These
geometries can be different, often with inner loop Geometry coarser than the outer loop one. By default no
resolution changes are performed for the background (to save unnecessary computations), so the background
and the increment may be at different resolutions. Yaml key :code:`change background resolution` can be
set to :code:`true` (default :code:`false`) to interpolate the background to the same resolution as the
increment before applying the SABER covariance, e.g.:

.. code-block:: yaml

  background error:
    covariance model: SABER
    change background resolution: true
    saber central block:
      ...
    saber outer blocks:
    - ...

Background and increment geometries can also be changed by certain SABER outer blocks, e.g. blocks
performing an interpolation to a different Geometry (e.g. :code:`interpolation` (shown below) or
:code:`SpectralToGauss`). In this case, the increment's geometry is changed passing through the SABER
block multiplication and its adjoint, and the background's geometry is changed accordingly if
:code:`state variables to inverse` yaml option specified for this block is not empty.


.. code-block:: yaml

  background error:
    covariance model: SABER
    saber central block:
      ...
    saber outer blocks:
    - saber block name: interpolation
      inner geometry:
        ...
      forward interpolator:
        local interpolator type: oops unstructured grid interpolator
      inverse interpolator:
        local interpolator type: oops unstructured grid interpolator
      state variables to inverse:   # if this key is present with non-empty list of variables all
                                    # variables in the background will be interpolated to the increment Geometry
      - stream_function

.. _SABER_ensemble_other_geometry:

For the ensemble covariances, the ensemble by default is expected to be on the same Geometry as the
increment that is passed to the background error covariance. It is also possible to read ensemble
perturbations that are on another geometry, described by an Atlas FunctionSpace, using two yaml keys:

- :code:`ensemble geometry`: describes the FunctionSpace of the perturbations;
- :code:`ensemble pert on other geometry`: lists the files containing the perturbations.

The perturbations are not read using the model io, because they are not on the model Geometry. They are
read directly as Atlas fields on the FunctionSpace given by :code:`ensemble geometry`.

The covariance must still be applied to an increment on the model Geometry. The :code:`saber outer blocks`
of the ensemble covariance must therefore go from the geometry of the perturbations (their inner side) to
the model Geometry (their outer side), for instance with an interpolation block. SABER checks that the
grid of the perturbations is the same as the grid on the inner side of the outer blocks, and stops with an
error if it is not.

The localization is applied to the perturbations (see (see Eq. :eq:`eq-localization-application`), so it is built on the FunctionSpace of the perturbations
(the inner side of the outer blocks), and not on the model Geometry. Its blocks must therefore be blocks
that work on this FunctionSpace, for instance :code:`spectral analytical filter` followed by
:code:`spectral to gauss` for a Gaussian grid. For example, with perturbations on a Gaussian grid F14 and a
model on a cubed-sphere grid:

.. code-block:: yaml

  background error:
    covariance model: SABER
    covariance type: ensemble
    ensemble geometry:                     # FunctionSpace of the perturbations
      function space: StructuredColumns
      grid:
        type: regular_gaussian
        N: 14
      halo: 1
      groups:
      - variables: [air_horizontal_streamfunction, air_horizontal_velocity_potential]
        levels: 70
    ensemble pert on other geometry:       # files of the perturbations
      members from template:
        pattern: '%MEM%'
        nmembers: 2
        template:
          filepath: <path>/perturbation_%MEM%
          variables: [air_horizontal_streamfunction, air_horizontal_velocity_potential]
    localization:                          # optional, on the ensemble FunctionSpace (F14)
      saber central block:
        saber block name: spectral analytical filter
        function:
          horizontal daley length: 2000e3
      saber outer blocks:
      - saber block name: spectral to gauss
    saber outer blocks:                    # from the ensemble FunctionSpace (F14) to the model Geometry
    - saber block name: gauss to cubed-sphere-dual
      gauss grid uid: F14

The keys of the ensemble on another geometry are:

:code:`ensemble geometry`
  The FunctionSpace of the perturbations, with the keys of a geometry: :code:`function space`, :code:`grid`,
  :code:`halo`, :code:`partitioner`... The number of levels of each variable is set in :code:`groups` (each
  group has a list of :code:`variables` and a number of :code:`levels`). Without :code:`groups`, the levels
  of the model variables are used.

:code:`ensemble pert on other geometry`
  The members (:code:`members` or :code:`members from template`, see :ref:`Members <SABER_ensemble_members>`),
  in which the configuration of a member has the keys:

  - :code:`filepath`: the path of the file, without the extension. Optional keys are :code:`member` (an index
    appended to the path), :code:`one file per task`, :code:`netcdf extension` (default :code:`nc`) and
    :code:`check dimensions` (default :code:`true`).
  - :code:`variables`: the variables to read.

.. _SABER_ensemble_parallel_io:

**Perturbations written with parallel I/O.** The perturbations can also be read from files written by the
:ref:`write fields <write_fields>` block with the option :code:`parallel IO: true`, for instance when
:ref:`ProcessPerts` writes filtered perturbations on a non-model grid. With this option, all the MPI tasks write
to a single file, in which the grid points are ordered by their global index (so the file does not depend on the
MPI distribution). The name of the file is the one given to the :code:`write fields` block with a counter
appended (for instance :code:`wb1_F12_inc_1.nc`, :code:`wb1_F12_inc_2.nc`, ...).

To read these files, the keys are different from above:

- in the configuration of the member (the :code:`template`, or each item of :code:`members`):
  :code:`parallel IO: true`, and :code:`filename` (the full name of the file, with its extension) instead of
  :code:`filepath`;
- next to :code:`members` or :code:`members from template`, i.e. not inside the member configuration:
  :code:`grid name`, the name of the Atlas grid on which the files were written (for instance :code:`F12` for a
  Gaussian grid with :code:`N: 12`). It must be the grid of :code:`ensemble geometry`.

.. code-block:: yaml

  ensemble pert on other geometry:
    grid name: F12                           # next to members from template
    members from template:
      pattern: '%MEM%'
      nmembers: 2
      template:
        filename: <path>/wb1_F12_inc_%MEM%.nc   # written by write fields
        variables: [eastward_wind, northward_wind]
        parallel IO: true

For the :code:`Hybrid` SABER covariance, one can specify a different model Geometry for different components, using
:code:`geometry` yaml section at the level of covariance components. For example, the yaml outline below has a
two-component :code:`Hybrid` covariance with each component on
`atlas` `RegularGaussianGrids <https://sites.ecmwf.int/docs/atlas/design/grid/#regulargaussiangrid>`_ with different resolutions:

.. code-block:: yaml

  background error:
  covariance model: SABER
  saber central block:
    saber block name: Hybrid
    components:
    ###########################################################################
    # Component 1 - F14 grid
    ###########################################################################
    - weight:
        value: 1.0
      covariance:
        ensemble geometry:
          function space: StructuredColumns
          grid:
            type: regular_gaussian
            N: 14
        saber central block:
          ...
        saber outer blocks:
          ...
    ###########################################################################
    # Component 2 - F24 grid
    ###########################################################################
    - weight:
        value: 1.0
      covariance:
        ensemble geometry:
          function space: StructuredColumns
          grid:
            type: regular_gaussian
            N: 24
        saber central block:
          ...
        saber outer blocks:
          ...

SABER and 4DEnVar covariances
-----------------------------

SABER covariances can be used in 4DEnVar applications. For 4DEnVar, the user needs to specify ensembles for each of the subwindows, a 
single localization for all subwindows for the ensemble covariance, and a single parametric covariance for all subwindows (if using hybrid background error
covariances). Parametric block chains (used for ensemble covariance localization and for parametric covariances) take into account
time dimension and include time cross-covariances unless otherwise specified. 

.. code-block:: yaml

    background error:
      covariance model: SABER
      time covariance: univariate  # optional, default is "multivariate duplicated"
      saber central block:
        ...
      saber outer blocks:
      - ...
