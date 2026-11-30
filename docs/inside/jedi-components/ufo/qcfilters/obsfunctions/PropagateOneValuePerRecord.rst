.. _PropagateOneValuePerRecord:

PropagateOneValuePerRecord
-----------------------------

The :code:`PropagateOneValuePerRecord` ObsFunction takes :code:`variable to propagate`'s value
at the in-record location (specified by :code:`in-record location of value to propagate`) of a record and
propagates it to all entries in the record. This ObsFunction should therefore only be used for data sets
that have been grouped into records (otherwise an exception is raised).

Options
^^^^^^^
Required:

- :code:`in-record location of value to propagate`: The in-record location of the value you'd like to propagate.
  For example, if you know a variable has values :code:`[-3,-4,-5]` in a record (of length 3), and you want to
  propagate the :code:`-4`, you'd set :code:`in-record location of value to propagate` to be :code:`1`. Alternatively,
  you could also set it to :code:`-2`, as negative indices will scan from the back (similar to behaviour in numpy indexing).
  If an index is given which is out of bounds for the record, then a :code:`missing` value will be propagated.
- :code:`variable to propagate`: The variable which you'd like to extract values from.

Optional:

- :code:`propagation direction`: If set to :code:`from original`, per-record values are propagated from the original
  ObsSpace of :code:`variable to propagate` into both the original and companion (extended) records of the variable
  being assigned. If set to :code:`from extended`, values are propagated from the extended ObsSpace of
  :code:`variable to propagate` into both the extended and companion (original) records of the variable being assigned.
  Only for use when the ObsSpace has been extended and :code:`propagate to companion as well` is set to :code:`true`,
  otherwise an exception is raised.
- :code:`propagate to companion as well`: If set to :code:`true`, the per-record values of :code:`variable to propagate`
  are propagated from :code:`propagation direction` into both the extended and companion (original) records
  of the variable being assigned. If set to :code:`false`, the per-record values are only propagated to the rest of
  the record. Default value is :code:`false`. If the ObsSpace is not extended and :code:`propagate to companion as well`
  is set to :code:`true`, an exception is raised.
- :code:`skip derived`: When :code:`true`, it removes the special treatment given to :code:`Derived` groups
  which are passed to :code:`variable to propagate`. This special treatment is described in
  :ref:`Derived Variables <Derived-Variables>`.

Note: The ObsSpace extension is produced with the following yaml options:

.. code-block:: yaml

   extension:
     allocate companion records with length: N

where ``N`` is an integer equal to the number of entries in each extended companion record. 

Note: If an empty record in the ObsSpace is being propagated it will leave the companion record entries as missing.


Example: Propagate first value of ObsValue/Value in each record to DerivedMetaData/FirstValue
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the first value of :code:`ObsValue/Value` from each record into all entries of the
record of the assignment variable :code:`DerivedMetaData/FirstValue`.

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/FirstValue
      type: float
      function:
        name: ObsFunction/PropagateOneValuePerRecord
        options:
          variable to propagate: ObsValue/Value # [0.3,-4,3,2,1,100,0.2]
          skip derived: true
          in-record location of value to propagate: 0

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2]`. Additionally, the variable
:code:`ObsValue/Value` has values :code:`[0.3,-4,3,2,1,100,0.2]`. Then after this routine, the 
variable :code:`DerivedMetaData/FirstValue` will have values :code:`[0.3,-4,-4,-4,-4,100,100]`.

Example: Propagate second value of MetaData/dateTime in each record to DerivedMetaData/SecondDateTime
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the second value of :code:`MetaData/dateTime` from each record into all entries of the
record of the assignment variable :code:`DerivedMetaData/SecondDateTime`. Note that if a record
has less than two locations, then a missing value is used.

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/SecondDateTime
      type: datetime
      function:
        name: DateTimeObsFunction/PropagateOneValuePerRecord
        options:
          variable to propagate: MetaData/dateTime 
          in-record location of value to propagate: 1

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2]`. Additionally, the variable
:code:`MetaData/dateTime` has values
:code:`[1523667600,1523667610,1523667611,1523667612,1523667613,1523667620,1523667621]`. Then after this routine,
the variable :code:`DerivedMetaData/SecondDateTime` will have values
:code:`[_,1523667611,1523667611,1523667611,1523667611,1523667621,1523667621]`.

Example: Propagate last value of MetaData/dateTime in each record to DerivedMetaData/LastDateTime
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the last value of :code:`MetaData/dateTime` from each record into all entries of the
record of the assignment variable :code:`DerivedMetaData/LastDateTime`.

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/LastDateTime
      type: datetime
      function:
        name: DateTimeObsFunction/PropagateOneValuePerRecord
        options:
          variable to propagate: MetaData/dateTime 
          in-record location of value to propagate: -1

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2]`. Additionally, the variable
:code:`MetaData/dateTime` has values
:code:`[1523667600,1523667610,1523667611,1523667612,1523667613,1523667620,1523667621]`. Then after this routine,
the variable :code:`DerivedMetaData/LastDateTime` will have values
:code:`[1523667600,1523667613,1523667613,1523667613,1523667613,1523667621,1523667621]`.

Example: Propagating to both the original and extended ObsSpace, highlighting skip derived option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates first value of :code:`ObsValue/Value` from each record in the original ObsSpace
into all entries of assignment variable :code:`DerivedMetaData/PropagatedFirstValue`'s
original and companion record locations. As a bonus, it also highlights the use of the
:code:`skip derived` option.

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/PropagatedFirstValue
      type: float
      function:
        name: ObsFunction/PropagateOneValuePerRecord
        options:
          propagate to companion as well: true
          propagation direction: from original
          variable to propagate: ObsValue/Value
          skip derived: true
          in-record location of value to propagate: 0

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2]` prior to extending the
ObsSpace. Additionally, the variable :code:`ObsValue/Value` has values :code:`[0.3,-4,3,2,1,100,0.2]`.
Then, say the ObsSpace is extended so each companion record has 3 entries. Now,
:code:`ObsValue/Value` has values :code:`[0.3,-4,3,2,1,100,0.2,_,_,_,_,_,_,_,_,_]`. After calling the above
yaml snippet, :code:`DerivedMetaData/PropagatedFirstValue` will have values
:code:`[0.3,-4,-4,-4,-4,100,100,0.3,0.3,0.3,-4,-4,-4,100,100,100]`.

When :code:`true`, the option :code:`skip derived` ensures that :code:`DerivedObsValue/Value` 
isn't given priority and used instead of :code:`ObsValue/Value`. For example, if :code:`DerivedObsValue/Value`
exists and has values :code:`[0,1,2,3,4,5,6]`, then without setting :code:`skip derived` to be :code:`true`
the above yaml snippet would set :code:`DerivedMetaData/PropagatedFirstValue` equal to
:code:`[0,1,1,1,1,5,5,0,0,0,1,1,1,5,5,5]`.

Example: Propagate last value of MetaData/sentence in each record to original and extended ObsSpace
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the last value of :code:`MetaData/sentence` from each record in the original ObsSpace
into all entries of assignment variable :code:`DerivedMetaData/PropagatedLastWord`'s 
original and companion record locations. 

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/PropagatedLastWord
      type: string
      function:
        name: StringObsFunction/PropagateOneValuePerRecord
        options:
          variable to propagate: MetaData/sentence
          propagate to companion as well: true
          propagation direction: from original
          in-record location of value to propagate: -1

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2]` prior to extending the
ObsSpace. Additionally, the variable :code:`MetaData/sentence` has values
:code:`["here","is","a","nice","string","with","words"]`. Then, say the ObsSpace is extended so each companion
record has 1 entry. Now, :code:`MetaData/sentence` has values
:code:`["here","is","a","nice","string","with","words",_,_,_]`. After calling the above
yaml snippet, :code:`DerivedMetaData/PropagatedLastWord` will have values
:code:`["here","string","string","string","string","words","words","here","string","words"]`.

Example: Propagate from extended to original without overwriting existing values in extended (must use :code:`where`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the first value of :code:`DerivedObsValue/Value` from each record in the
extended ObsSpace into the variable :code:`DerivedMetaData/ExtendedFirstValueOnlyInOriginal`
of its companion record in the original ObsSpace. All locations in the extended ObsSpace of 
:code:`DerivedMetaData/ExtendedFirstValueOnlyInOriginal` are left untouched since the filter is only
applied in the original ObsSpace (where :code:`MetaData/extendedObsSpace` is 0).

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedMetaData/ExtendedFirstValueOnlyInOriginal
      type: float
      function:
        name: ObsFunction/PropagateOneValuePerRecord
        options:
          propagate to companion as well: true
          propagation direction: from extended
          variable to propagate: DerivedObsValue/Value
          in-record location of value to propagate: 0
    where:
    - variable:
        name: MetaData/extendedObsSpace
      is_in: 0

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2,_,_,_,_,_,_,_,_,_]` after extending the
ObsSpace. The variable :code:`DerivedObsValue/Value` has values  :code:`[0,1,2,3,4,5,6,33,45,60,0.5,_,23,-2.1,4,0]`.
Before calling the above yaml snippet, :code:`DerivedMetaData/ExtendedFirstValueOnlyInOriginal` already has values
:code:`[_,_,_,_,_,_,_,0,1,2,0,1,2,0,1,2]` (we choose all values to be missing in the original ObsSpace for simplicity).
After calling the above yaml snippet, :code:`DerivedMetaData/ExtendedFirstValueOnlyInOriginal` will have values
:code:`[33,0.5,0.5,0.5,0.5,-2.1,-2.1,0,1,2,0,1,2,0,1,2]`.

Note: Commenting out the :code:`where` option in the above snippet would yield
:code:`DerivedMetaData/ExtendedFirstValueOnlyInOriginal` with values
:code:`[33,0.5,0.5,0.5,0.5,-2.1,-2.1,33,33,33,0.5,0.5,0.5,-2.1,-2.1,-2.1]`.

Example: Propagating values into the same variable's original ObsSpace (must use :code:`where`)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example propagates the first value of :code:`DerivedObsValue/Value` from each record in
the extended ObsSpace into its companion record in the original ObsSpace, overwriting any existing values
of :code:`DerivedObsValue/Value` in the original ObsSpace. Writing into the same variable requires
specifying this variable both in the :code:`ObsFunction` and the :code:`Variable Assignment`. All 
locations in the extended ObsSpace of :code:`DerivedObsValue/Value` are left untouched since the filter
is only applied in the original ObsSpace (where :code:`MetaData/extendedObsSpace` is 0).

.. code-block:: yaml

  - filter: Variable Assignment
    assignments:
    - name: DerivedObsValue/Value
      type: float
      function:
        name: ObsFunction/PropagateOneValuePerRecord
        options:
          propagate to companion as well: true
          propagation direction: from extended
          variable to propagate: DerivedObsValue/Value
          in-record location of value to propagate: 0
    where:
    - variable:
        name: MetaData/extendedObsSpace
      is_in: 0

As an explicit example, say the original ObsSpace contains 3 records grouped by :code:`MetaData/sequenceNumber`,
and :code:`MetaData/sequenceNumber` has values :code:`[0,1,1,1,1,2,2,_,_,_,_,_,_,_,_,_]` after extending the
ObsSpace. The variable :code:`DerivedObsValue/Value` has values  :code:`[0,1,2,3,4,5,6,33,45,60,0.5,_,23,-2.1,4,0]`.
After calling the above yaml snippet, :code:`DerivedObsValue/Value` will have values
:code:`[33,0.5,0.5,0.5,0.5,-2.1,-2.1,33,45,60,0.5,_,23,-2.1,4,0]`.

Note: Commenting out the :code:`where` option in the above snippet would yield
:code:`DerivedObsValue/Value` with values :code:`[33,0.5,0.5,0.5,0.5,-2.1,-2.1,33,33,33,0.5,0.5,0.5,-2.1,-2.1,-2.1]`.
