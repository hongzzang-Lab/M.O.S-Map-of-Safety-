# M.O.S | Map of Safety

#### 보행 중 위험 요소를 감지하고 이동 가능한 경로를 추천하는 엣지 비전 시스템

`Raspberry Pi 5` · `YOLO / NCNN` · `OpenCV` · `OSMnx` · `Flask`

[데모 갤러리](results/gallery.md) · [동작 흐름](#pipeline) · [저장소 구성](#repository-layout)

## Overview

M.O.S는 실버카에 장착한 카메라와 GPS를 활용해 보행 중 마주치는 장애물을 감지합니다. 지도에서 도보 경로 후보를 계산하고, 시야에 들어온 장애물의 거리와 통과 가능성을 분석해 웹 화면에 표시합니다.

## Pipeline

| 단계 | 처리 |
| --- | --- |
| 경로 계산 | OSMnx와 NetworkX로 도보 경로 후보를 계산하고 결과를 캐싱 |
| 객체 탐지 | YOLO로 객체를 탐지하고 Raspberry Pi에서 NCNN 추론 사용 |
| 거리 추정 | IPM으로 영상 좌표를 지면 좌표로 변환해 거리 추정 |
| 경로 분석 | PathPlanner로 통과 가능성을 판단하고 Gemini로 위험 요소와 경로 선택 이유를 설명 |
| 시각화 | Flask API를 통해 탐지 결과와 지도 경로를 웹 UI에 제공 |

## Results

실버카 하드웨어, 객체 탐지·GPS 추적, 경로 안전성 분석 화면은 [데모 갤러리](results/gallery.md)에서 볼 수 있습니다.

## Repository Layout

| 경로 | 내용 |
| --- | --- |
| [`Data_Processing/`](Data_Processing/) | 데이터 전처리 노트북 |
| [`edge_sensing/`](edge_sensing/) | 카메라 추론과 NCNN 모델 |
| [`logic server/`](logic%20server/) | Flask API, IPM, 경로 판단 및 위험 분석 |
| [`mapping_ui/`](mapping_ui/) | 도보 경로 계산, 캐시 및 웹 템플릿 |
| [`requirement.txt`](requirement.txt) | Python 의존성 |
