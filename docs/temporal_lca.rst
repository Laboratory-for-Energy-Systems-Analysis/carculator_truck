Calendar-year lifecycle impacts
===============================

``carculator_truck`` can optionally assign its completed truck inventory to
calendar years. The ordinary lifetime LCIA and exports are unchanged. The
temporal result is an additional, auditable view of the same foreground
exchanges.

Quick start
-----------

Complete the truck model and inventory as usual::

   from carculator_truck import (
       InventoryTruck,
       TruckInputParameters,
       TruckModel,
       fill_xarray_from_input_parameters,
   )

   inputs = TruckInputParameters()
   inputs.static()
   _, array = fill_xarray_from_input_parameters(
       inputs,
       scope={"size": ["40t"], "powertrain": ["BEV"], "year": [2025]},
   )
   model = TruckModel(array, cycle="Regional delivery")
   model.set_all()
   inventory = InventoryTruck(model, scenario="SSP2-NPi")

   schedule = inventory.lifecycle_schedule()
   impacts = inventory.calculate_temporal_impacts()
   audit = inventory.temporal_coverage()

``year`` is the truck cohort year and ``calendar_year`` is the event year.
The result separates manufacturing, use, maintenance, replacement and end of
life. The default normalization reports one truck; use
``normalization="functional_unit"`` for the model's tonne-kilometre functional
unit.

Truck maintenance frequency
---------------------------

All truck sizes and powertrains use a one-year maintenance frequency by
default:

.. list-table:: Default truck maintenance timing
   :header-rows: 1
   :widths: 34 18 48

   * - Powertrain
     - Frequency
     - Cell-specific distance threshold
   * - ICEV-d and ICEV-g
     - Every 1 year
     - ``1 * kilometers per year``
   * - HEV-d and PHEV-d/PHEV-e
     - Every 1 year
     - ``1 * kilometers per year``
   * - BEV and catenary-electric variants
     - Every 1 year
     - ``1 * kilometers per year``
   * - FCEV
     - Every 1 year
     - ``1 * kilometers per year``

This is a harmonized temporal allocation convention, not a claim that every
truck receives the same workshop operations. Heavy-vehicle schedules are often
condition-, duty- and distance-based. Official Mercedes-Benz truck material,
for example, lists scopes from 12 months/60,000 km to longer intervals. The
annual model convention chooses a common family resolution and derives the
distance trigger from each modelled truck's annual mileage. See the
`Mercedes-Benz Trucks service-scope card
<https://service-info.mercedes-benz-trucks.com/media/wysiwyg/DSB/DSB_HelpCard_NextService_EN.pdf>`_.

A threshold reached at the end of an operating year is assigned to that year,
so annual service starts in the cohort year. A fractional allocation in the
last partial operating year preserves the lifetime maintenance total; it is an
accounting allocation, not a fractional workshop visit.

Timing by component and exchange type
-------------------------------------

.. list-table:: Truck temporalization contract
   :header-rows: 1
   :widths: 24 19 37 20

   * - Component or burden
     - Lifecycle stage
     - Default timing
     - Recurrence basis
   * - Frame, suspension, wheels, tyres, assembly and lightweighting
     - Manufacturing
     - Cohort year
     - Once per truck
   * - Combustion engine, exhaust, gearbox, retarder, motor and power electronics
     - Manufacturing
     - Cohort year
     - Once per truck
   * - Initial traction battery
     - Manufacturing
     - Cohort year
     - Once per truck
   * - Traction-battery replacements
     - Replacement
     - Completed model's distance/calendar threshold; throughput is used when
       it is the available lifetime basis
     - Modelled count, including fractional legacy counts
   * - Lead-acid starter batteries
     - Manufacturing
     - Cohort year as an aggregated production exchange
     - The inventory uses a five-year physical lifetime to calculate pack
       demand, but does not expose separate starter-battery events
   * - Initial fuel-cell stack and balance of plant
     - Manufacturing
     - Cohort year
     - Once per truck
   * - Fuel-cell replacements
     - Replacement
     - Stack operating-hour lifetime times cycle speed; truck timing retains
       the stopped portions used by its replacement-count calculation
     - Modelled replacement count
   * - Depot, pantograph and catenary charging infrastructure
     - Manufacturing
     - Cohort year as the truck's allocated infrastructure share
     - Infrastructure lifetime and fleet throughput are already embedded in
       the allocated amount; no separate charger-replacement event
   * - Scheduled vehicle maintenance
     - Maintenance
     - Every operating year
     - Truck-specific annual mileage threshold
   * - Electricity, hydrogen, diesel and methane supply
     - Use
     - Every operating year, with exact final-year distance
     - Per vehicle-kilometre
   * - Exhaust, methane leakage, abrasion, noise and refrigerant emissions
     - Use
     - Every operating year
     - Per vehicle-kilometre
   * - Road construction and road maintenance
     - Use
     - Every operating year
     - Per vehicle-kilometre
   * - Tyre and other wear-part replacement
     - Existing production or maintenance boundary
     - Not a separate component event
     - Wear emissions remain annual and distance-proportional
   * - Used replacement battery
     - End of life
     - Each traction-battery replacement year
     - One disposal share per replacement
   * - Used-lorry treatment, final battery and other explicit disposal
     - End of life
     - One year after the last operating year
     - Once at final end of life

The starter-battery and charging-infrastructure rows are deliberate boundary
statements. Their physical lifetime assumptions affect aggregate quantities,
but the foreground does not yet expose independent event ledgers from which an
exact replacement year could be reconstructed.

Policy overrides
----------------

Manufacturing may be spread before the cohort year and maintenance may be
overridden in years::

   from carculator_utils import TemporalPolicy

   policy = TemporalPolicy(
       manufacturing={
           "vehicle": {-2: 0.25, -1: 0.50, 0: 0.25},
           "battery": {-1: 0.4, 0: 0.6},
       },
       maintenance_interval_years=2,
       end_of_life_offset=1,
   )
   impacts = inventory.calculate_temporal_impacts(policy)

A mapping can target the full ``combined_dim`` label, a powertrain, the truck
family or ``"default"``. An explicit kilometre threshold takes precedence::

   distance_based = TemporalPolicy(
       service_intervals={"maintenance": 80_000}
   )

Annual backgrounds, electricity and limitations
------------------------------------------------

For each event year, characterization factors and national electricity are
interpolated independently. ``background_horizon="hold"`` uses the nearest
available endpoint; ``"error"`` rejects an event outside the background
horizon. The electricity horizon has the same choices through the background
configuration key ``"temporal electricity horizon"``.

Supplier-embedded dismantling or disposal remains with its supplier event.
Fuel recipes remain cohort-specific, although electricity linked to annual
fuel preparation is updated by event year. This is calendar allocation, not
discounting or dynamic atmospheric-fate LCIA.

Inspect ``inventory.lifecycle_events.to_dataset()`` and
``inventory.temporal_coverage(policy)`` for the exchange ledger, resolved
maintenance frequency, horizons and timing coverage. The shared
``carculator_utils`` calendar-year guide is the normative API reference.
