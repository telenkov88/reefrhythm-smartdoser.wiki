This guide will help you set up control of a dosing pump in Home Assistant for devices that use MQTT topics in the format /ReefRhythm/<unique_id>/dose. 
You will create necessary UI elements and automation for the process.

Prerequisites:
* Home Assistant with MQTT integration configured.
* Access to the Home Assistant configuration files.


## Step 1: Create Helpers


### Toggle for Direction

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Toggle.
* Name it `Dosing Pump Direction`
* Select icon `mdi:cog-clockwise`

### Number for Amount

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Number.
* Name it `Dosing Pump Remains`
* Select icon `mdi:cup-water`
* Select display mode `input field`
* Specify a range (e.g., minimum 0, maximum 1000).
* Set the unit of measurement to mL.


### Number for Duration

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Number.
* Name it `Dosing Pump Duration`
* Select icon `mdi:timer-10`
* Specify a range (e.g., minimum 1, maximum 3600).
* Select display mode `input field`
* Set the unit of measurement to `seconds`.

## Button for Refilling Container

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Button.
* Name it `Refill Dosing Pump`
* Select icon `mdi:battery-plus-variant`

## Button for Start Dosing

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Button.
* Name it `Start Dosing Pump`
* Select icon `mdi:water-pump`

## Button for Stop Dosing

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Button.
* Name it `Stop Dosing Pump`
* Select icon `mdi:close-octagon`

# Step 2: Add Automation

Add the following automation to your automations.yaml file. 
This automation listens for the button press and sends the MQTT message with the required parameters.

```
- alias: "Start Dosing Pump"
  trigger:
    - platform: event
      event_type: state_changed
      event_data:
        entity_id: input_button.start_dosing_pump
  action:
    - service: mqtt.publish
      data_template:
        topic: "/ReefRhythm/<unique_id>/pumpX/dose"
        payload: >
          {
            "id": 1,  # Hardcoded ID of the pump
            "direction": {% if is_state('input_boolean.dosing_pump_direction', 'on') %}1{% else %}0{% endif %}, 
            "amount": {{ states('input_number.dosing_pump_amount') | float }}, 
            "duration": {{ states('input_number.dosing_pump_duration') | float }}
          }
  mode: single

- alias: "Stop Dosing Pump"
  trigger:
    - platform: event
      event_type: state_changed
      event_data:
        entity_id: input_button.stop_dosing_pump
  action:
    - service: mqtt.publish
      data_template:
        topic: "/ReefRhythm/<unique_id>/stop"
        payload:  >
          {"id": 1} # Hardcoded ID of the pump
  mode: single


- alias: "Refill Dosing Pump"
  trigger:
    - platform: event
      event_type: state_changed
      event_data:
        entity_id: input_button.refill_dosing_pump
  action:
    - service: mqtt.publish
      data_template:
        topic: "/ReefRhythm/`<unique_id>`/refill"
        payload:  >
          {"id": 1} # Hardcoded ID of the pump
  mode: single


```
### **Replace <unique_id> and id with with the appropriate pump number.**


## Step 3: Validate and Restart Home Assistant

* Validate your configuration in Home Assistant via `Developer tools` > `Yaml` > `Check Configuration`.
* Restart Home Assistant to apply the changes via `Developer tools` > `Yaml` > `Restart` > `Restart Home Assistant`.




# Step 4: Add UI Elements to Dashboard
1. Navigate to your Home Assistant Dashboard.
3. Click on Edit Dashboard.
4. Click on Add Card.
5. Select Entities.
6. Add the following entities to the card:
* `input_boolean.dosing_pump_direction` (Toggle for Direction)
* `input_number.dosing_pump_amount` (Number for Amount)
* `input_number.dosing_pump_duration` (Number for Duration)
* `input_button.start_dosing_pump` (Button for Start Dosing)
* `input_button.stop_dosing_pump` (Button for Start Dosing)
* `input_button.refill_dosing_pump` (Button for Refill Dosing container)
5. Click Save.







![Screenshot 2024-05-16 202317](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/500a39ed-ecf6-438d-b55d-e2378bc7a1de)
![Screenshot 2024-05-16 202332](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/ccfda517-f134-4ac5-b819-29781b68b3c2)
