
All settings are optional. The card should work without setting any parameters in yaml or via GUI. 

```yaml
type: custom:area-card-plus    ### type of the card
area: living-room              ### choose your area
show_camera: true              ### choose if you want to show a camera entity
camera_view: live              ### choose camera mode
theme: sand                    ### choose your theme
tap_action:                    ### choose tap_action
  action: more-info
double_tap_action:             ### choose double_tap_action
  action: more-info
hold_action:                   ### choose hold_action
  action: more-info
mirrored: true                 ### lets you mirror the card layout
alert_classes:                 ### choose the alert classes (motion & window are default)
  - motion
  - window
sensor_classes:                ### choose your sensor classes (temperature & humidity are default)
  - temperature
  - humidity
toggle_domains: []             ### choose your toggle_domains (all possible values will be shown at default)
popup_domains:                 ### choose the domains which are shown in popup view (all possible values will be shown at default)
  - person
  - update
  - calendar
columns: 4                     ### how many columns will be shown in popup view
customization_domain: []       ### choose the customization for toggle_domains
customization_alert: []        ### choose the customization for alert_domains
customization_sensor: []       ### choose the customization for sensor_domains
hide_unavailable: true         ### only shows entities that are NOT in state "unavilable"
layout: vertical               ### choose horizontal/vertical layout (vertical works best in section view smaller 3)
```