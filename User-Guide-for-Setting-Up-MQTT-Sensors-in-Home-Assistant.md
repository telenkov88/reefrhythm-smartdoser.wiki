# Overview

This guide explains how to set up MQTT sensors in Home Assistant for devices that use MQTT topics in the format /ReefRhythm/<unique id>/pumpX, where X can range from 1 to 9 for devices with multiple pumps.
Prerequisites

* Home Assistant with MQTT integration configured.
* Access to the Home Assistant configuration files.

## Step 1: Configure MQTT Sensors

* Open your configuration.yaml file. This file is usually located in your Home Assistant configuration directory.
* Add the following MQTT sensor configurations:

`mqtt:`
  `sensor:`
    `- name: "<sensor name>"`
      `state_topic: "/ReefRhythm/<unique_id>/pumpX"`
      `value_template: "{{ value_json.remain }}"`
      `unit_of_measurement: 'ml'`
      `icon: "mdi:cup"`
      `json_attributes_topic: "/ReefRhythm/<unique_id>/pumpX"`
      `unique_id: "doser_{{ value_json.name | replace(' ', '_') | regex_replace('[^a-z0-9_]', '', ignorecase=True) | lower }}"`

    `- name: "<sensor name> Free Memory"`
      `state_topic: "/ReefRhythm/<unique_id>/free_mem"`
      `value_template: "{{ value_json.free_mem }}"`
      `unit_of_measurement: 'kB'`
      `icon: "mdi:memory-arrow-down"`
      `json_attributes_topic: "/ReefRhythm/<unique_id>/free_mem"`
      `unique_id: "doser_{{ value_json.name | replace(' ', '_') | regex_replace('[^a-z0-9_]', '', ignorecase=True) | lower }}_free_mem"`
