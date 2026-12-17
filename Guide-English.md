# Guide (English)

[Deutsche Anleitung](Anleitung-Deutsch) | [Home](Home)

With **Vacation settings** you define once what should happen during a vacation. After that, one switch is enough.

- **Heaters** are set to a fixed temperature (per device). If someone changes it, the integration resets it immediately.
- **Sockets** are kept in a fixed state (on or off).
- **Automations** are disabled. At the end only those that were enabled before are enabled again.

Each of the three groups has its own **end**. When a group ends, its original state is restored.

## 1. Installation

1. Open HACS, click the three dots at the top right, then **Custom repositories**.
2. Add `https://github.com/nachio-rp/vacation_settings` as type **Integration**.
3. Install "Urlaubseinstellungen" in HACS and restart Home Assistant.
4. Settings → Devices & services → **Add integration** → choose "Urlaubseinstellungen".

The integration then appears in the list:

![Integration in Devices & services](images/01-integration.jpg)

## 2. Choose devices

Click the **gear icon** (Configure). The menu opens:

![Options menu](images/02-options-menu.jpg)

Go through the three groups one after another. Finally choose **Save and finish**. Your changes only apply after that.

### Heaters

Choose all heaters (`climate` devices) that should get a fixed temperature, and confirm with **OK**.

![Choose heaters](images/03-heaters.jpg)

The integration then asks for the vacation temperature of **each** heater. The field is pre-filled with the stored value, so you can always view and change it here later. The allowed range follows the device.

![Vacation temperature](images/04-heater-temperature.jpg)

### Sockets

Choose the sockets (switches or lights).

![Choose sockets](images/05-sockets.jpg)

Define for each socket whether it should be **on** or **off** during the vacation.

![Socket state](images/06-socket-state.jpg)

### Automations

Choose the automations that should be disabled during the vacation. At the end only those that were enabled before are enabled again.

![Choose automations](images/07-automations.jpg)

## 3. Plan and start the vacation

Open the **Urlaubseinstellungen** device in Devices & services. All controls are there:

![Device page](images/08-device-page.jpg)

| Element | Function |
|---|---|
| **Vacation mode** (switch) | On = vacation applies. Off = **cancel**, everything is restored as after a regular end. |
| **Start** | Shared start (date and time). Empty = immediately when switched on. |
| **End heaters / sockets / automations** | Each has its own end. Empty = applies until you switch it off. |
| **Clear end …** (buttons) | Empty the respective end. |
| **Status** (sensor) | `inactive`, `scheduled`, `active` or `finished`. |

Steps:

1. Enter the start and the ends you want.
2. Switch **Vacation mode** on. If the start is in the future, the status is *scheduled* and nothing changes on the devices.
3. At the start the rules are applied. When each group ends, the integration restores the original values.
4. To cancel early, switch **Vacation mode** off.

### Entering date and time

The Home Assistant date picker first saves the date with 00:00. Then set the time in the **hh** and **mm** fields. An end should be after the start. Otherwise that group is not active, and the status sensor shows it in the `invalid_end` attribute.

## 4. Behavior in detail

- The original values (temperature, state, automation on/off) are stored and survive restarts.
- If a device is unreachable at the start, the rule is applied as soon as it is available again.
- If a device is unreachable at the end, the integration tries to restore it again later.
- **Loop protection:** If a device has to be corrected more than 5 times within 5 minutes, the integration pauses for 2 minutes and writes a warning to the log. Usually another system is changing the device back.
- Heater temperatures are limited to the range the device allows.
- If you remove the integration, everything is restored.

## 5. FAQ

**Can I change the temperature later?** Yes: Configure → Heaters → OK. The temperature is pre-filled. Then **Save and finish**.

**The end is not saved.** Check that date and time are set and that the end is after the start (`invalid_end` attribute of the status sensor).

**A device does not switch back.** Check the log. If the device is unreachable at the end, the integration tries again later.

**Tip:** Try the integration with test devices first (one socket, one heater, one harmless automation).
