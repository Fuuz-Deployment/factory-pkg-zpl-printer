# Factory Sim Labels Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **ZPL label printer**
simulator (`zpl-printer`), which is [Part 1, Factory Sim ZPL Printer](https://marketplace.fuuz.com/apps/factory-sim-zpl-printer) and runs in Docker on your own computer.

A 4-inch industrial thermal label printer on raw TCP 9100 that shows what it printed. Design and print labels from Fuuz. Bootcamp course 1.

The package adds 14 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim ZPL Printer](https://marketplace.fuuz.com/apps/factory-sim-zpl-printer): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim Labels@0.2.0.fuuz](Plant%20Sim%20Labels@0.2.0.fuuz) from this repo.
5. Once per tenant, before you save a design: add the label fields and the Zpl render format with `setup.graphql` ([how](https://github.com/Fuuz-Deployment/fuuz-plant-sim/blob/main/sims/fuuz/labels/README.md)). A tenant with the MES Label Designer already has most of them.
6. Open **Plant Sim Label Designs** (/simsLabels/plantSimLabelDesigns), run **labelsSeed** once for the 5 sample designs, then print one to the simulator. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Screens: Plant Sim Label Designs
- Routes: Label Designs
- Data flows: labelsPrint, labelsOnSignal, labelsSeed, labelsDesignApi, labelsSignalDistilleryModbus, labelsSignalCheeseLogix, labelsSignalFoodPlantOpcua, labelsSignalAutoPlantMqtt, labelsSignalMqttFactory, labelMapBourbonPallet, labelMapCheddarPalletSscc, labelMapMilkCase, labelMapVinTag, labelMapAsmCase

Version 0.2.0. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
