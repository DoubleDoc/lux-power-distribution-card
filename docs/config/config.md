# Config

## Full config

The config has a series of nested objects in the config. Below is a all the highest level objects

```yaml
type: custom:lux-power-distribution-card
inverter_count: number # required
battery: nested object # required
parallel: nested object # optional
refresh: nested object # optional
grid: nested object # required
consumption: nested object # required
pv: nested object # optional
temp: nested object # optional
update_time: nested object # optional
status_codes: nested object # optional
title: string # optional
generator: nested object # optional (fork)
feed_spacing: boolean # optional (fork)

```

### `inverter_count`

The `inverter_count` is a required config. It must be a positive integer, and it indicates the number of inverters configured.

### `title`

Adds a title to the top of the card.

### `battery`

```yaml
battery:
    soc_entities: list of entities # required
    flow_entities: list of entities # conditionally required
    invert_flow: boolean # optional
    discharge_live_entities: list of entities  # conditionally required
    charge_live_entities: list of entities # conditionally required
    capacity_ah_entities: list of entities # optional
    voltage_entities: list of entities # optional
    parallel_average_voltage: boolean # optional
    voltage_decimal: boolean # optional
    runtime_location: string # optional
    depth_of_discharge: number, entity or list of entities # optional
    charge_target_soc: number # optional
    shared: boolean # optional
    shared_index: number # optional
    parallel_flow_entity: entity # optional
    parallel_soc_entity: entity # optional
    show_parallel_soc_entity: boolean # optional
```

| Config | Description |
|---|---|
| `soc_entities` | List of entities of the battery state-of-charge (SoC). |
| `flow_entities` | List of entities of the battery flow. This is when charge and discharge is combined in one entity, where  positive value is charge and negative is discharge. This is required, if `discharge_live_entities` and `charge_live_entities` are not used. |
| `invert_flow` | When using the `flow_entities` to indicate battery flow, this flips charge and discharge. |
| `discharge_live_entities` | List of entities of the battery discharge. This is required along with `charge_live_entities` if `flow_entities` is not used. |
| `charge_live_entities` | List of entities of the battery charge. This is required along with `discharge_live_entities` if `flow_entities` is not used. |
| `capacity_ah_entities` | List of entities of the battery capacity. Used to calculate the battery runtime remaining. |
| `voltage_entities` | List of entities of the battery voltage. |
| `parallel_average_voltage` | This is used when there are parallel inverters, it will average the voltages when _parallel_ is selected. Otherwise the voltage will not be show when _parallel_ is selected. |
| `voltage_decimal` | Show the battery voltage with 1 decimal (e.g. `52.8 Vdc` instead of `52 Vdc`). Fork: when `voltage_decimal` isn't set, the voltage follows the entity's display precision in Home Assistant (or the decimals in its state, at most 2); set it to `false` for whole volts. In the UI editor this is the three-way choice _display precision_ / _1 decimal_ / _whole volts_. |
| `runtime_location` | Can be `left`, `bottom`, or `both`. If `capacity_ah_entities` and `voltage_entities` are used, the remaining battery runtime will be calculated: while discharging, the time down to `depth_of_discharge`; while charging, the time up to `charge_target_soc`. Without `runtime_location`, neither estimate is shown. |
| `depth_of_discharge` | Used when the runtime is calculated: how far (%) the battery is set to discharge. A number (default 20), an entity whose state is the percentage (e.g. the inverter's cut-off SOC setting), or a list of entities, one per inverter (the parallel view uses the first). Falls back to 20 when the value isn't numeric. |
| `charge_target_soc` | The SoC the charging time is calculated to (1-150, default `90`), e.g. "remaining to charge to 90%". Values above 100 are accepted for inverters that charge past 100% (e.g. 101% for top balancing); the time is then calculated up to that value. |
| `shared` | Set to `true` when parallel inverters share one battery bank. The SoC, voltage and capacity are then read from one inverter only, and the runtime uses the combined flow of all inverters, so every view shows the same runtime. Each inverter still shows its own charge/discharge power. |
| `parallel_flow_entity` | An entity with the combined battery flow of all inverters. Opened as the history graph when the battery is clicked in the _Parallel_ view. |
| `parallel_soc_entity` | An entity with the combined SoC of all inverters. Opened as the history graph in the _Parallel_ view, and shown as the SoC there if `show_parallel_soc_entity` is on. |
| `show_parallel_soc_entity` | Show `parallel_soc_entity` as the SoC in the _Parallel_ view, instead of the average of the inverters. |
| `shared_index` | Which inverter reports the shared battery, counting from `0` (default `0`, the first inverter). Only used with `shared`. |

### `parallel`

This is for when multiple inverters are configured. The card has no limit, but all entity lists must have the same numenr of items. When there are multiple inverters configured, there is a selector at the top left of the screen that can be used to select which inverter you want to show the info for. In the list, there is also an entry called **Parallel**. This will add or average all the values between te inverters.

```yaml
parallel:
    parallel_first: boolean # optional
    aliases: list of strings  # conditionally required
```

| Config | Description |
|---|---|
| `parallel_first` | Boolean. If `parallel_first` is true, the **Parallel** option in the selector will be shows first and be the default view, otherwise it will be last. |
| `aliases` | This is the aliases for the different inverters and how they will be identified on different places. This or the `lux_dongles` list in `refresh` is required. |

### `refresh`

```yaml
refresh:
    lux_dongles: list of strings # conditionally required
    action: action # optional
    inverter_actions: list of actions # optional
    button_location: string # optional
```

| Config | Description |
|---|---|
| `lux_dongles` | List of inverter serial numbers that is used for the refresh button, or as the indicators when there are multiple. This or the `aliases` in `parallel` is requried when using multiple inverters. |
| `action` | A standard Home Assistant [action](https://www.home-assistant.io/dashboards/actions/) run by the refresh button instead of the LuxPower refresh service, the same as a card's `tap_action`. Use it for other integrations, e.g. to press a refresh button. It is used in the _Parallel_ view, and for any inverter without its own entry in `inverter_actions`. |
| `inverter_actions` | Optional list of actions, one per inverter (same order as the other lists), run when that inverter is selected. In the _Parallel_ view (when `action` isn't set) every inverter is refreshed the way its own view would. Use `action: none` for an inverter that should fall back to `action`, or to its `lux_dongles` refresh. |
| `button_location` | The location of the refresh button. Can be `left`, `right`, `both` or `none` (the default, no button). |

Without `action` or `inverter_actions` the refresh button works as before, using `lux_dongles`. Both can be set in the UI editor.

For example, to press another integration's refresh button(s):

```yaml
refresh:
    button_location: right
    action:
        action: perform-action
        perform_action: button.press
        target:
            entity_id:
                - button.sna6000_refresh_data
```

Or one refresh button per inverter (the _Parallel_ view presses both):

```yaml
refresh:
    button_location: right
    inverter_actions:
        - action: perform-action
          perform_action: button.press
          target:
              entity_id: button.inverter_1_refresh
        - action: perform-action
          perform_action: button.press
          target:
              entity_id: button.inverter_2_refresh
```

### `grid`

```yaml
grid:
    flow_entities: list of entities # required
    parallel_flow_entity: entity # optional
    invert_flow: boolean # optional
    voltage_entities: list of entities # optional
    indicators: # optional
        hue: boolean # optional
        dot: boolean # optional
    generator_power_entities: list of entities # optional
    generator_voltage_entities: list of entities # optional
    parallel_average_voltage: boolean # optional
    voltage_decimal: boolean # optional
```

| Config | Description |
|---|---|
| `flow_entities` | List of entities of the grid flow. |
| `parallel_flow_entity` | An entity that indicated the combined grid flow. Used when using multiple inverters for a history graph. |
| `invert_flow` | Flips grid flow by multiplying by `-1`. |
| `voltage_entities` | List of entities of the grid voltage. This is also used to indicate if there is no grid. |
| `indicators.hue` | If set and the grid voltage drops to 0, the grid image will become dimmer. (Requires the `voltage_entities`.) |
| `indicators.dot` | If set and the grid voltage drops to 0, a red indicator will be added next to the grid voltage text. (Requires the `voltage_entities`). |
| `generator_power_entities` | List of entities of the generator power. |
| `generator_voltage_entities` | List of entities of the generator voltage. This is also used to indicate if there is no grid. |
| `parallel_average_voltage` | This is used when there are parallel inverters, it will average the voltages when _parallel_ is selected. Otherwise the voltage will not be show when _parallel_ is selected. |
| `voltage_decimal` | Show the grid (and generator) voltage with 1 decimal (e.g. `231.4 Vac` instead of `231 Vac`). Fork: when `voltage_decimal` isn't set, the voltage follows the entity's display precision in Home Assistant (or the decimals in its state, at most 2); set it to `false` for whole volts. In the UI editor this is the three-way choice _display precision_ / _1 decimal_ / _whole volts_. |

### `consumption`

```yaml
consumption:
    home_entities: list of entities # required
    combined_consumption_entity: entity # optional
    backup_entities: list of entities # optional
    allocated_power_entity: entity # optional
```

| Config | Description |
|---|---|
| `home_entities` | List of entities for the home consumption. |
| `combined_consumption_entity` | This is used when there are parallel inverters, it will combine the home consumption when parallel is selected. |
| `backup_entities` | List of entities for the backup consumption. This is used when there is no power to the home consumption entities and the grid voltage is 0. |
| `allocated_power_entity` | One power entity (W) for the power allocated to devices, shown next to the home. It takes a single entity, not a list: to show several devices, combine them in a helper first (see [Allocated power entity](../../README.md#allocated-power-entity)). |

### `pv`

```yaml
pv:
    combined_entities: list of entities # conditionally required
    combined_parallel_entity: entity # optional
    array_1_entities: list of entities # conditionally required
    array_2_entities: list of entities # optional
    array_3_entities: list of entities # optional
```

| Config | Description |
|---|---|
| `combined_entities` | List of entities of the solar power. This combined list will show one value per inverter, or  acombined value on parallel. |
| `combined_parallel_entity` | An entity that indicated the combined solar power. Used when using multiple inverters for a history graph. |
| `array_1_entities` | List of entities of the individual solar array. |
| `array_2_entities` | List of entities of the individual solar array. |
| `array_3_entities` | List of entities of the individual solar array. |

### `temp`

```yaml
temp:
    entities: list of entities # optional
```

| Config | Description |
|---|---|
| `entities` | List of entities of the temperature of the inverters. |

### `update_time`

```yaml
update_time:
    entities: list of entities # optional
    show_datetime: boolean # optional
    show_time_since: boolean # optional
    has_timestamp_attribute: boolean # optional
```

| Config | Description |
|---|---|
| `entities` | List of entities for the update times. |
| `show_datetime` | If set to true, the last updated time will show on the card. |
| `has_timestamp_attribute` | If the entities have a `timestamp` attribute, it can calculate how long ago the card updated. |
| `show_time_since` | This is only used if the entities have `timestamp` attributes. It calculated how long ago the card updated. |

### `status_codes`

```yaml
status_codes:
    entities: list of entities # optional
    overwrite_as_normal: list of numbers # optional
    overwrite_as_warning: list of numbers # optional
    overwrite_as_error: list of numbers # optional
    code_names: map of code: name # optional (fork)
    description_entities: list of entities # optional (fork)
    fault_entities: list of entities # optional (fork)
    warning_entities: list of entities # optional (fork)
    fault_names: map of bit: name # optional (fork)
    warning_names: map of bit: name # optional (fork)
    fault_text_entities: list of entities # optional (fork)
    warning_text_entities: list of entities # optional (fork)
```

| Config | Description |
|---|---|
| `entities` | 	List of entities of the status codes. |
| `overwrite_as_normal` | List of codes that will be handled as a normal level regardless of the assigned default. |
| `overwrite_as_warning` | List of codes that will be handled as a warning level regardless of the assigned default. |
| `overwrite_as_error` | List of codes that will be handled as a error level regardless of the assigned default. |
| `code_names` | Status code → name, e.g. `17: Standby`. Replaces the card's built-in name for that code, and the text of `description_entities`. The level (colour) still comes from the card's table and the `overwrite_as_*` lists. |
| `description_entities` | One per inverter (same order as the other lists). The entity's state, as Home Assistant shows it (enum sensors show their translated label), is used as the status name instead of the built-in one. For example EG4 Web Monitor's `…_operating_state` sensor. `code_names` still win. |
| `fault_entities` | One per inverter: the fault code entity, a bitmask. A non-zero code adds a red line such as `Fault E019 BUS overvoltage`: each set bit n is shown as E0nn, with its name from `fault_names` if one is set. The raw code (hex) is shown when you hover over the line. |
| `warning_entities` | Same as `fault_entities` for warning codes, shown as orange `W0nn` lines. |
| `fault_names` / `warning_names` | Bit → name, e.g. `19: BUS overvoltage`. Bits without a name show only their code. |
| `fault_text_entities` / `warning_text_entities` | One per inverter: an entity whose state is the text of the active faults or warnings (e.g. an integration's "Active Fault (Text)" sensor). Shown as written, unless it reads `OK`, `No Faults`, `No Warnings`, `None`, `Normal`, `0` or is empty. With a bitmask entity too, the text is added after the codes unless `fault_names` / `warning_names` already name them. |

Each inverter's view shows only its own fault and warning lines. The _Parallel_ view shows every inverter's, named after the inverter; when all inverters report exactly the same, it's one line marked `(all)`. Entries beyond `inverter_count` (for example both inverters of a parallel group shown as one with `inverter_count: 1`) belong to no single view, so they're shown in every view, named `Inverter 2`, … or by `parallel.aliases`.

For EG4 / Luxpower inverters, [eg4.md](../eg4.md) has a ready-made set of names to paste.

### `generator` (fork)

Shows a generator in one of two wirings. Without this block (and without the older options below) the card looks and works exactly like upstream.

<img src="../images/battery-generator-simulated.png" width="450" />

```yaml
generator:
    architecture: battery | grid # required
    power_entity: entity # required (grid with several inverters: power_entities)
    power_entities: list of entities # grid only, one per inverter
    voltage_entity: entity # optional (grid with several inverters: voltage_entities)
    voltage_entities: list of entities # grid only, one per inverter
    frequency_entity: entity # optional
    thd_entity: entity # optional
    running_entity: entity # optional, battery only
    active_threshold: number # optional, battery only
    add_to_battery_flow: boolean # optional, battery only
```

| Config | Description |
|---|---|
| `architecture` | One generator, in one of two wirings. `battery`: the generator charges the batteries directly on the DC bus (through its own chargers and the BMSs), not through the inverter. It is drawn above the battery with an animated feed into it, and the grid stays visible. `grid`: the generator replaces the grid (upstream's original behaviour, same as `grid.generator_power_entities` / `generator_voltage_entities`). While its power is above 0 and the grid is idle (0 W) or down (0 V), the grid's icon, power and voltage are replaced by the generator's, labelled "Generator", and the grid-down `indicators` are off. |
| `power_entity` | Generator power (W). |
| `voltage_entity` | Generator voltage (Vac). |
| `frequency_entity` | Generator frequency (Hz). One entity, also with `architecture: grid` (it's the generator's own reading). Shown only when set. |
| `thd_entity` | Generator voltage THD (%). One entity, as `frequency_entity`. With `architecture: battery` it's shown whenever the generator is, 0% included. |
| `running_entity` | An on/off entity. While `on`, the generator is always shown, with every configured reading (zeros too). While `off` or when not set, it's shown only while power is above `active_threshold`, and zero voltage/frequency are hidden. Either way, the feed into the battery only animates while power is above 0. |
| `active_threshold` | Watts. Default 0. |
| `add_to_battery_flow` | Default `true`: generator power counts towards the battery. The arrow and label between the inverter and the battery still show the inverter's own flow, and a `Net` line under the battery voltage shows the battery's total (inverter plus generator; `+` charging, `−` discharging) while the generator adds power. The runtime uses that total. |

With `architecture: battery` the generator belongs to the whole battery bank, so it's shown (and added to the battery flow) in the parallel view or when `inverter_count` is 1.

With `architecture: grid` each inverter reports the power (and voltage) it takes from the generator, so `power_entities` and `voltage_entities` have one per inverter; the _Parallel_ view adds up the power and averages the voltage.

The older keys still work on their own: `battery_generator:` (the battery options above, without `architecture`) and `grid.generator_power_entities` / `grid.generator_voltage_entities` (plus `grid.generator_frequency_entity` / `grid.generator_thd_entity`). Using `generator:` together with them is an error. The UI editor's _Generator_ section always saves the `generator:` block, and converts the older keys the first time you change something there.

### `feed_spacing` (fork)

`feed_spacing: true` shortens the PV → inverter and inverter → home feeds so they don't touch the icons at either end, like the grid feed. Default `false` (upstream's look).

A live example with `architecture: battery` and `feed_spacing: true` (the status line uses the names from [eg4.md](../eg4.md)):

<img src="../images/battery-generator-live.png" width="450" />

## Example configs

There are several configs that can be used directly when you are using LuxpowerTek integration.

For EG4 inverters (Luxpower OEM hardware) with the [EG4 Web Monitor](https://github.com/joyfulhouse/eg4_web_monitor) integration, see the [EG4 example](../../README.md#example-with-eg4-web-monitor) in the README. For a refresh button, set `refresh.action` to press the integration's refresh button (see [`refresh`](#refresh)) instead of using `lux_dongles`. The README also has a [template sensor for `update_time`](../../README.md#last-update-time-from-other-integrations), since EG4 Web Monitor's last-polled sensor is a plain timestamp.

Here are examples for [a single inverter](lux_single_no_sn.yaml) and [dual inverters](lux_dual_no_sn.yaml) that don't have the serial numbers in the entity names. The only functional update to these examples is that the `lux_dongles` needs to be updated with your inverter's serial number to use the refresh functionality.

This example of [a single inverter](lux_single_with_sn.yaml) and [dual inverters](lux_dual_with_sn.yaml) does include the serial number in the entity name. The _single_ example, and one of the _dual_ examples, has the serial number `12345678`. Do a _find-and-replace_ to update it to your inverter's serial number. The second inverter in the _dual_ example has a serial number of `98765432`. The letters at the front of the serial number needs to be updated to use the refresh functionality.