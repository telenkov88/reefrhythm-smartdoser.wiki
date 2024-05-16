This guide will help you set up control of a dosing pump in Home Assistant for devices that use MQTT topics in the format /ReefRhythm/<unique_id>/pumpX, where X can range from 1 to 9 for devices with multiple pumps. 
You will create necessary UI elements and automation for the process.

Prerequisites:
* Home Assistant with MQTT integration configured.
* Access to the Home Assistant configuration files.


## Step 1: Create Helpers
### Toggle for Direction

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Toggle.
* Name it Dosing Pump Direction.

### Number for Amount

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Number.
* Name it Dosing Pump Amount.
* Set the unit of measurement to mL.
* Specify a range (e.g., minimum 0, maximum 1000).

### Number for Duration

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Number.
* Name it Dosing Pump Duration.
* Set the unit of measurement to seconds.
* Specify a range (e.g., minimum 1, maximum 3600).

## Button for Start Dosing

* Navigate to Settings > Devices & Services > Helpers.
* Click + Create Helper.
* Select Button.
* Name it Start Dosing Pump.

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
```
**Replace <unique_id> with the actual device ID and pumpX with the appropriate pump number.**

# Step 3: Add UI Elements to Dashboard
1. Navigate to your Home Assistant Dashboard.
2. Click on Add Card.
3. Select Entities.
4. Add the following entities to the card:
* input_boolean.dosing_pump_direction (Toggle for Direction)
* input_number.dosing_pump_amount (Number for Amount)
* input_number.dosing_pump_duration (Number for Duration)
* input_button.start_dosing_pump (Button for Start Dosing)

5. Click Save.