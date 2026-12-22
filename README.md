### Hi, I'm Pratik 👋

Industrial IoT and automation engineer in Hyderabad. I spent over ten years on the plant side programming PLCs, servo drives and HMIs, and now I build the path that takes machine data from the shop floor to a dashboard: sensors, industrial protocols, edge gateways and cloud pipelines.

**Currently:** IIoT Application Engineer at eLT Edge
**Work with:** Mitsubishi FX5U / MR-JE, Siemens TIA Portal (S7-1200/1500), multi-brand drives, Modbus, Profinet, BACnet, OPC UA, MQTT, Node-RED, AWS IoT Core, Python

**My platform: industrial-backend (private)**

The backend and dashboard I built and run for live plant data. The repo is private because it handles production data from running plants.
- Receives machine data over MQTT from Node-RED gateways at each plant, through a VPN
- Stores it in PostgreSQL and shows which machines are running, their OEE, why they stopped, and whether the data can be trusted
- Manages gateway certificates and VPN access, and sends phone alerts
- Ships through GitHub Actions: tests and a secret scan on every push; a release tag builds the Docker image, checks it next to production, swaps it in and rolls back on its own if it is unhealthy

Built with Node.js, PostgreSQL, MQTT, Docker, systemd and OpenVPN on Oracle Cloud.

**Gateways and protocols**
- [protoprobe](https://github.com/pratik-kadam-automation/protoprobe): desktop tool that talks to PLCs over Modbus, S7, SLMP, OPC UA and BACnet, finds live tags and exports gateway config
- [nodered-gateway-reference](https://github.com/pratik-kadam-automation/nodered-gateway-reference): my config-driven Node-RED standard for PUSR M300 gateways, with a watch-only MQTT monitor
- [plc-simulators](https://github.com/pratik-kadam-automation/plc-simulators): Modbus TCP simulator and frame decoder for testing gateways without a machine on the bench
- [industrial-protocol-cheatsheets](https://github.com/pratik-kadam-automation/industrial-protocol-cheatsheets): notes on Modbus, MQTT, OPC UA, S7 and SLMP, where every hex example is generated and tested
- [opcua-lab](https://github.com/pratik-kadam-automation/opcua-lab): how I learned OPC UA in Python, ending in a simulated dairy pasteurizer

**Field notes and case studies**
- [iiot-field-notes](https://github.com/pratik-kadam-automation/iiot-field-notes): problems I hit running IIoT gateways and their backend, what caused them and how I checked the fix
- [rooftop-solar-om-case-study](https://github.com/pratik-kadam-automation/rooftop-solar-om-case-study): taking a 930 kW rooftop plant from about 66% to 85-89% of expected output
- [camera-test-bench](https://github.com/pratik-kadam-automation/camera-test-bench): trying a camera and lighting setup before committing to a vision system
- [industrial-motion-patterns](https://github.com/pratik-kadam-automation/industrial-motion-patterns): servo homing and a stand-in Node-RED HMI, runnable without hardware
- [PLC-SAP-Integration](https://github.com/pratik-kadam-automation/PLC-SAP-Integration): handing PLC production data to SAP through a file handshake

**In progress:** [industrial-hmi](https://github.com/pratik-kadam-automation/industrial-hmi), an on-prem tag setup and HMI builder (early stage), and [industrial-contracts](https://github.com/pratik-kadam-automation/industrial-contracts), the shared data formats behind it.

**Learning now:** AWS Solutions Architect Associate, then Ignition and IEC 62443 basics.

Open to Industrial IoT / OT-IT integration roles.

📫 [LinkedIn](https://www.linkedin.com/in/pratik-kadam-18d04n73d01e2310)
