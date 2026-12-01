# M.O.S | Map of Safety

![Edge: Raspberry Pi 5](https://img.shields.io/badge/Edge-Raspberry%20Pi%205-238636.svg) ![Detector: YOLO / NCNN](https://img.shields.io/badge/Detector-YOLO%20%2F%20NCNN-0969da.svg) ![Routing: OSMnx](https://img.shields.io/badge/Routing-OSMnx-8250df.svg)

#### 카메라와 지도로 보행 중 장애물을 확인하고 안전한 이동 경로를 추천합니다.

> *같은 목적지에도 여러 도보 경로가 있습니다.* M.O.S는 실버카의 시야에 들어온 장애물과 지도상의 경로 후보를 한 화면에 보여줍니다.

## Demo Links

<p align="center">
  <a href="results/gallery.md"><b>프로토타입·화면</b></a> &nbsp;·&nbsp;
  <a href="#pipeline"><b>동작 흐름</b></a> &nbsp;·&nbsp;
  <a href="#installation"><b>실행 준비</b></a>
</p>

## Abstract

보행 중 만나는 장애물은 지도만으로 알기 어렵습니다. M.O.S는 카메라 영상에서 객체를 추적하고 IPM으로 지면 거리를 추정합니다. Flask 서버는 인식 결과와 경로 후보를 웹 화면에 제공하고, 경로 위험 분석에는 Gemini를 사용합니다.

## Pipeline

**Perception:** Camera → YOLO 추론·추적 → IPM 거리 추정 → 전방 장애물 목록

**Routing:** 출발지·목적지 → OSMnx / NetworkX → 도보 경로 후보·캐시

**Recommendation:** 장애물 거리·종류 → 통과 가능성 판단 → 위험 설명·경로 추천

Details: [edge inference](edge_sensing/run_edge.py) · [IPM](logic%20server/ipm_transform.py) · [route engine](mapping_ui/map_engine.py) · [Flask API](logic%20server/app.py)

## Demo Results

| 결과물 | 확인할 내용 |
| --- | --- |
| 실버카 프로토타입 | 카메라와 하드웨어 장착 구성 |
| 객체 탐지·GPS 화면 | 영상의 탐지 표시와 지도의 위치 추적 |
| 경로 안전성 분석 | 위험 구간과 추천 경로 표시 |

[데모 갤러리 열기](results/gallery.md)

## Installation

```shell
python -m pip install -r requirement.txt
```

[엣지 진입점](edge_sensing/run_edge.py)은 동봉된 NCNN 모델을 사용합니다. [Flask 진입점](logic%20server/app.py)은 5001번 포트를 사용하며, 엣지 코드와 별도로 카메라와 모델을 로드합니다. 전체 데모에는 카메라 입력과 Gemini 연동 설정이 필요합니다.

웹 화면의 주요 API는 `/video_feed`, `/api/get_routes`, `/api/check_passability`, `/api/recommend`입니다.
