# Smart device registration in Cisco Packet Tracer

I configured a simulated smart home in two stages. First I connected wireless devices to a home gateway. Then I tested management through a dedicated registration server. The change separated basic network connectivity from device registration.

```mermaid
flowchart TD
    A[Simulated smart devices] --> B[Wireless home gateway]
    B --> C[Registration server]
    C --> D[Device monitoring]
    E[Environmental changes] --> A
```

## Review and reproduce

Open the [illustrated report](cuvar-lab-08-IS3413.pdf) in a PDF viewer. Figures 2 and 3 show the gateway and server configurations. Figures 4 and 5 document the environmental controls and a scripted object.

To recreate the checks, install Cisco Packet Tracer and start a blank simulation. The original Packet Tracer save file is unavailable.

1. Add a home gateway and a compatible wireless smart device. Match the device's wireless settings to the gateway and confirm that the device appears in the gateway view.
2. Add a reachable server with the IoT service enabled. Register the device with that server and confirm it appears in the server's device list.
3. Change one environmental setting, such as temperature, and observe a compatible sensor. Compare its state with the earlier reading.

When registration fails, check the wireless connection before changing the server configuration. The report records a simulation, with no claims about physical devices.
