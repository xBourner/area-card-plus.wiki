# Screenshots & Explanation

<details>
<summary>Show Content</summary>

### More Info/ Popup View

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/popup-view.png" alt="Area Card Plus Header" width="100%">

  - **Popup View** - Displays all entities in the area
  - **Tile Cards** - Shows controllable cards at default
  - **Columns** - Specify how many columns will be shown in the popup (still one on mobile view)



### Appearance


<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/appearance_area.png" alt="Area Card Plus Appearance" width="40%">

- **Theme** - Choose a theme for the card.
- **Vertical/Horizontal** - Choose the layout of the card. Default is vertical. See top screenshots.
- **V1/V2** - Choose the design of the card. Default is V1. See top screenshots.
- **Mirror Card Layout** - Display content on the right side instead of the left. <br>
  <img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/mirror.png" alt="Area Card Plus Appearance" width="40%">
- **Show Icon** - Choose if you want to see icon, picture of both. Also wotks when camera feed is shown. <br>
  <img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/image.png" alt="Area Card Plus Appearance" width="40%">
- **Show Camera Feed instead of area picture** - Will show an assigned camera feed instead of icon/picture.
- **Area Icon** - Choose the icon to be shown. Default is the icon you specified in your HA area settings.
- **Area Icon Color** - Choose the icon color. Default is the primary color of your theme.
- **Area Name** - Choose a different name if you like. Default is the name in your HA area settings.
- **Area Icon Color** - Choose the name color. Default is the primary text color of your theme.
- **CSS** - You can add some CSS to the card directly. You can add css properties to the name and icon.
- **Tap, Double Tap & Hold Behavior** - Specify which action will happen if you click the card.


### Alert Classes

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/alert-classes.png" alt="Area Card Plus Alert Classes" width="40%">

- **Alert Classes** - Specify the device_classes of binary sensors to show in the card. Default are all available classes of the area.
- **Color** - Change all icon colors for device_classes (binary_sensor) at once.
- **Alert CSS** - Change all CSS properties for device_classes (binary_sensor) at once. For example font-size.
- **Add Feature** - See below for more information about Customization

### Cover

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/cover.png" alt="Area Card Plus Cover" width="40%">

- **Cover** - Specify the device_classes of covers to show in the card. Default are all available classes of the area.
- **Color** - Change all icon colors for device_classes (covers) at once.
- **Cover CSS** - Change all CSS properties for device_classes (cover) at once. For example font-size.
- **Add Feature** - See below for more information about Customization

### Sensor Classes

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/sensor.png" alt="Area Card Plus Sensor Classes" width="40%">

- **Sensor Classes** - Specify the device_classes of sensors to show in the card. Default are all available classes of the area.
- **Color** - Change all icon colors for device_classes (sensors) at once.
- **Add Feature** - See below for more information about Customization

### Domain

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/domain.png" alt="Area Card Plus Domain" width="40%">

- **Domain** - Specify the domains to show in the card. Default are all available domains of the area.
- **Color** - Change all icon colors for all domains at once.
- **Domain CSS** - Change all CSS properties for all domains at once. For example font-size.
- **Hide State Off** - Will hide the domains without an active entity to save some space.
- **Add Feature** - See below for more information about Customization

### Popup

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/popup.png" alt="Area Card Plus Popup" width="40%">

- **Number of Columns** - Specify the amount of columns you will see in the popup
- **Popup Domain** - Specify the domains to show in the popup. Default are all available domains of the area.
- **Edit Filter** - Add filters to only show entities that have the same label.
- **Hide Entities** - Lets you hide entities you dont want to show in the popup. All available entities from your chosen area should be listed here.
- **Add Entities** - If you miss any entity or you can't assign them with the correct area. You can add it here to the popup.

### Customization

<img src="https://raw.githubusercontent.com/xbourner/area-card-plus/main/.github/img/customization-area.png" alt="Area Card Plus Customization" width="40%">

- **Icon** - Choose a different icon for the individual domain/device_class.
- **Color** - Choose a different icon color for the individual domain/device_class.
- **CSS** - Apply some CSS to the complete box of the individual domain/device_class.
- **Icon CSS** -  Apply some CSS to the icon only for the individual domain/device_class. For example animation for the icons.
- **Tap, Double Tap & Hold Behavior** - Specify which action will happen if you click the individual domain/device_class.


### Experimental
This feature is experimental and YAML only (for now)

Add this code

```yaml
customization_popup:  
  - type: light                           # change it to the domain you want
    card: |-
      type: custom:mushroom-light-card    # change card type to the card you want
      show_brightness_control: true       # use optional card features (not everything tested)
      show_color_control: true
      show_color_temp_control: true
      use_light_color: true
```

#### Animations

Add this (or other animation css code) to your yaml config.

```yaml
card_mod:
  style: |
    @keyframes rotation {
    0% {
      transform: rotate(0deg);
    }
    100% {
      transform: rotate(360deg);
    }}
```

And into one of the icon customizations:

```yaml
animation: rotation 1s linear infinite;
  ```  

<p align="right">
  <a href="#top">
    <img src="https://github.com/xBourner/status-card/blob/main/.github/img/top.png" alt="Back to Top" width="4%">
  </a>
</p>

</details>



