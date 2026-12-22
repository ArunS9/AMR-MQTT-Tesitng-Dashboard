# AMR MQTT Testing Dashboard (Node-RED)

Node-RED flow for the AMR Fleet Control and Testing dashboard (FlowFuse Dashboard 2.0).

## Contents
- `flows/AMR_MQTT_Testing_Dasboard.json`: the full flow (tab "AMR Fleet Control").

## Pages
Fleet home, Robot Status, Mission Builder, Auto-Loop, Chain Loops, Random Missions,
Mission Logs, AMR Recovery (with teleop), Battery, Robot Analytics, Test Report,
Database, Settings, Checklists (Checklist Studio at `/checklists`, Zoho WorkDrive).

## Requirements
- Node-RED with `@flowfuse/node-red-dashboard` (1.30 or newer)
- `node-red-node-mongodb` (and the `mongodb` npm module, v6) for MongoDB
- An MQTT broker shared with the FMS

## Import
1. In Node-RED: Menu → Import → choose the flow file → Import (choose **Replace** if asked).
2. Deploy, then open `http://<host>:1880/dashboard/page2` and press Ctrl+F5.
3. Check the MongoDB config node (host, port, database `nodered`, authSource `admin`)
   and enter its password in Node-RED. Passwords and tokens are not stored in this repository.
4. Enter the FMS settings in the Settings tab.
5. Checklists: Zoho settings are entered in the Checklist Studio (⚙) and kept on the
   Node-RED computer in `~/.node-red/checklists/zoho.json`, not in this repository.

## Notes
- Connection: no data for 6 s → STALE, 30 s (or the robot reports OFFLINE) → OFFLINE.
- Start charging steps can have a timer (⏱ min): Stop charging and the rest of the
  mission are sent when it runs out.
