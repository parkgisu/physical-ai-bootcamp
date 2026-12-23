# 피지컬 인공지능 부트캠프 (Physical AI Bootcamp)

부트캠프에서 배운 개념과 실습 코드, 프로젝트를 주제별로 기록합니다.

## 실습 목록

| 주제 | 실습 | 파일 |
| --- | --- | --- |
| MuJoCo 시뮬레이션 | Coastal 주방에 PiPER 로봇팔과 물체 배치하기 | [coastal.xml](coastal.xml) |

## MuJoCo 실습 · Coastal 주방과 AgileX PiPER

![MuJoCo scene](preview.png)

### 실행 방법

Python 3.12 환경에서 저장소 최상위 폴더를 열고 실행하세요.

```sh
python -m pip install -r requirements.txt
python -m mujoco.viewer --mjcf=coastal.xml
```

카메라 0은 주방 전체, 1은 블렌더 주변을 보여 줍니다. 사과와 바나나는 자유롭게 움직이며 PiPER의 6개 팔 관절과 그리퍼를 제어할 수 있습니다. 자동 집기와 블렌더 작동은 포함하지 않습니다.

### 모델 출처와 변경 사항

Standalone MJCF adaptation of RoboCasa test layout009 and style009. Cabinetry, walls, seating and window rebuilt using primitives. Static appliances, no blending logic. Free apple and banana with supplied collision meshes. AgileX PiPER with a fixed base and working position actuators.
Reference https://robocasa.ai/docs/build/html/assets/scenes.html
https://robocasa.ai/docs/build/html/assets/objects.html
https://robocasa.ai/docs/build/html/assets/fixtures.html
https://github.com/robocasa/robocasa/tree/8471065f52d088a0070d310c0d6ed599d099089e/robocasa/models/assets
Official Box archives listed in box_links_assets.json: fixtures_lightwheel (Blender015 and Blender015_Lid, Sink012, Stovetop011, RangeHood002, Refrigerator064), aigen_objs (apple_0, banana_0), textures (flower_ceramic, marble_5, dark_blue, white_square_tiles).
RoboCasa source license included. RoboCasa Team assets are used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) per the [project license](https://github.com/robocasa/robocasa#license). Layout, placement, collision settings and paths adapted. Original asset links are in box_links_assets.json.

PiPER model and meshes: https://github.com/google-deepmind/mujoco_menagerie/tree/0b8773ab17a2472e819ac366cd9f73d4df352435/agilex_piper
MIT, see agilex_piper/LICENSE. Scene qpos for joints 1..8 are relative to the source pose [0,1.04,-0.73,0,0.72,0,0.021,-0.021] (rad, finger slides in m). Limits shifted accordingly.
