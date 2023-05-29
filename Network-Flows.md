This page describes how OpenNEM calculates and derives flows between regions in a network.

# Flows Docs

This is calculated per interval, per network region and stored in the `at_network_flows` aggregate table.

## Steps 

1. Inputs:

 * Energy intervals, for each trading interval, for each region:
    - trading_interval
    - network_id
    - network_region
    - energy
    - emissions
    - emissions intensity

 * Interconnector intervals, for each interval for each interconnector:
    - trading_interval
    - interconnector_region_from
    - interconnector_region_to
    - generated
    - energy 

2. Generate flow for each interconnector from interconnector data.

   ex. 

   ```py
      {
         ('NSW1', 'VIC1'): 2928083.5116666667,
         ('NSW1', 'QLD1'): 1845378.0125,
         ('QLD1', 'NSW1'): 1845378.0125,
         ('SA1', 'VIC1'): 2263190.0225,
         ('TAS1', 'VIC1'): 9345725.368333332,
         ('VIC1', 'TAS1'): 9345725.368333332,
         ('VIC1', 'NSW1'): 2928083.5116666667,
         ('VIC1', 'SA1'): 2263190.0225
      }
   ```

3. Calculate for each region net imports / exports 

   ex.

   ```
                                   energy_imports  energy_exports
    network_id  network_region
    NEM         NSW1                      82.5             0.0
                QLD1                       0.0            55.0
                SA1                       22.0             0.0
                TAS1                       0.0            11.0
                VIC1                      11.0            49.5
   ```