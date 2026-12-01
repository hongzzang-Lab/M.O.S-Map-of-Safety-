# M.O.S | Map of Safety

![Edge: Raspberry Pi 5](https://img.shields.io/badge/Edge-Raspberry%20Pi%205-238636.svg) ![Detector: YOLO / NCNN](https://img.shields.io/badge/Detector-YOLO%20%2F%20NCNN-0969da.svg) ![Routing: OSMnx](https://img.shields.io/badge/Routing-OSMnx-8250df.svg)


#### Edge vision for detecting obstacles and recommending walking routes.

> *There is more than one way to reach the same destination.* M.O.S shows obstacles seen from a mobility walker alongside candidate walking routes on a map.

## Demo Links

<p align="center">
  <a href="results/gallery.md"><b>Prototype and screenshots</b></a> &nbsp;·&nbsp;
  <a href="#pipeline"><b>Pipeline</b></a> &nbsp;·&nbsp;
  <a href="#installation"><b>Setup</b></a>
</p>

## Abstract

Maps alone cannot show obstacles encountered while walking. M.O.S tracks objects in camera footage and estimates their ground-plane distance using inverse perspective mapping (IPM). A Flask server displays detections and candidate routes in a web interface, while Gemini helps explain route risks.

## Pipeline

**Perception:** Camera → YOLO detection and tracking → IPM distance estimation → obstacle list

**Routing:** Origin and destination → OSMnx / NetworkX → candidate walking routes and route cache

**Recommendation:** Obstacle distance and type → passability check → risk explanation and route recommendation

Details: [edge inference](edge_sensing/run_edge.py) · [IPM](logic%20server/ipm_transform.py) · [route engine](mapping_ui/map_engine.py) · [Flask API](logic%20server/app.py)

## Demo Results

| Demo | What it shows |
| --- | --- |
| Mobility walker prototype | Camera and hardware mounting |
| Object detection and GPS | Detection overlays and position tracking on the map |
| Route safety analysis | Risk segments and the recommended route |

[Open the demo gallery](results/gallery.md)

## Installation

```shell
python -m pip install -r requirement.txt
```

The [edge inference script](edge_sensing/run_edge.py) uses the included NCNN model. The [Flask server](logic%20server/app.py) runs on port 5001 and initializes its own camera and model. The full demo requires camera input and Gemini configuration.

The web UI uses `/video_feed`, `/api/get_routes`, `/api/check_passability`, and `/api/recommend`.
