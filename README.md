<h1 align="center">PTC Vuforia - Industrial Augmented Reality Authoring on Windows 10/11</h1>

<p align="center"><i>PTC Vuforia is an augmented reality authoring environment built for industrial field service and manufacturing teams. It lets engineers turn CAD models, sensor data and procedure documents into AR overlays, step-by-step work instructions and remote assistance sessions that technicians can follow on a headset, tablet or phone.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="PTC Vuforia on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://nikolaev-gang-4.github.io/ptc-vuforia/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About PTC Vuforia

PTC Vuforia is a commercial augmented reality authoring suite from PTC Inc., aimed at people who need to attach digital content to physical equipment rather than to build games or consumer filters. What separates it from generic AR toolkits is the industrial focus: marker and model target tracking tuned for factory floors, direct import of CAD assemblies, and a publishing pipeline that pushes the same experience to phones, tablets and AR headsets. The Windows application is where the content is assembled and published, while the runtime viewer lives on the device the technician carries.

The program was built for the situation where a machine is already installed and the documentation is scattered across PDFs, spreadsheets and the memory of a senior engineer. On a Windows workstation it reads STEP, JT, IGES and native CAD files, links them to work instruction steps, and exports a package that field staff can open on site. It sits alongside a PLM or asset management system rather than replacing one, and it usually shares a machine with CAD viewers, remote support tools and the usual office suite.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1909 (64-bit) | Windows 11 22H2 or later |
| CPU | Quad-core 2.5 GHz | Six-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU or network | DirectX 11 GPU, 2 GB VRAM; broadband for cloud publishing | DirectX 12 GPU, 4 GB VRAM; wired or stable Wi-Fi |
| Storage | 20 GB free on the system drive | 50 GB free on an SSD |
| Tracking targets | Printed or screen-displayed image targets | CAD model targets and spatial anchors for large assemblies |

## What It Does

* Tracks printed image markers, physical objects and CAD model targets through a connected camera or headset.
* Imports STEP, JT, IGES and native CAD assemblies and overlays them on the real machine at correct scale.
* Builds sequenced work instructions in which each step can carry text, callouts, animations and a required confirmation.
* Captures a technician's camera view and microphone during a live session so a remote expert can draw annotations in real time.
* Publishes a finished experience as a package that runs on phones, tablets and supported AR headsets.
* Connects instruction steps to sensor readings and machine data so the overlay reflects the current state of the equipment.
* Records completion events and step timing and exports them for review by supervisors and quality teams.

## Why It's Useful

A technician standing in front of an unfamiliar pump with a paper manual has to translate a diagram into the machine in front of them, and that translation is where mistakes happen. Overlaying the CAD model or an arrow at the correct bolt removes the translation step entirely. The same content works whether the person is holding a tablet or wearing a headset, so a single authoring effort covers several kinds of device.

Large assemblies are another place it earns its keep. A full plant model is too heavy to inspect in a viewer, but a work instruction only needs the subassembly being serviced. Vuforia lets an engineer pull in just that portion, attach the steps, and publish it, which is much faster than producing a illustrated procedure by hand and revising it every time the design changes.

Remote assistance changes the economics of a site visit. When a junior technician gets stuck, an expert can join from a desk, see the camera feed, and point at the right component instead of describing it over the phone. That shortens downtime and keeps the expert available for the next call rather than the next flight.

## Getting Started

1. Download the installer from the PTC eSupport portal, run it, and sign in with your PTC account when the license dialog appears.
2. Open the application and choose File > New Project, then set the project folder to a location on a local SSD rather than a network share.
3. In the project settings, pick your publish target (phone, tablet or headset) so the preview matches the device the technician will actually use.
4. Import a CAD assembly or image target from the Assets panel, then drag one work instruction step onto the timeline to create your first sequence.
5. Connect a camera or headset, press Preview, and point it at the printed target to confirm the overlay lines up before you publish.

## Common Tasks

**Overlay a CAD assembly on a physical machine.** Open Assets > Import CAD, choose the STEP or JT file, and set the tracking type to Model Target. Use the target training wizard to generate the recognition data, then preview with a camera pointed at the real equipment.

**Author a step-by-step work instruction.** Create a new procedure, add steps in the sequence panel, and attach text, callouts and a confirmation checkbox to each one. Publish the procedure and open it on a tablet to verify the order reads correctly on site.

**Start a remote assistance session.** Open the session panel, generate an invite link, and send it to the remote expert. The expert joins in a browser, sees the camera feed, and can draw on the shared view while you work.

**Review completion data after a shift.** Open the analytics view for the published procedure and filter by date and technician. Export the step timing and confirmation records as a spreadsheet for the quality team.

## FAQ

### Can I author content without a headset connected?

Yes. The Windows application previews overlays using a standard webcam, and you can lay out steps, targets and callouts entirely on screen. A headset is only needed when you want to test the experience as the technician will see it.

### What CAD formats can I bring into a project?

STEP, JT and IGES are supported directly, along with native files from the major CAD vendors when the corresponding converter is installed. Very large assemblies are best split before import so the published package stays within device memory limits.

### Does the published experience need a network connection?

Image and model target tracking runs on the device, so the core instructions work offline once the package is installed. Remote assistance sessions and sensor-linked steps do require a connection to the cloud service.

### How does licensing work across authoring machines?

Licenses are tied to a named user account rather than a single machine, so an engineer can sign in on a desktop and a laptop. Concurrent use on two machines with the same account is blocked, so close the application on one before opening it on the other.

## Notes

PTC, Vuforia and related marks are trademarks or registered trademarks of PTC Inc. or its subsidiaries. This page describes the Windows authoring application only; device support and feature availability depend on the licensed edition and the PTC release installed.