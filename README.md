# ADTi 61MP 61MAX V2 Surveyor Mapping Camera

The ADTi 61MAX V2 is ADTi's third-generation 61 MP full-frame camera module. It uses a Sony IMX455 back-illuminated sensor with drive-control circuitry and image-processing algorithms, a customized mechanical global inter-mirror shutter, and fixed-focus surveying lenses. The SDK control protocol can be opened to users.

Direct geotagging with a Pixhawk flight controller requires the separate ADTi POS&CTRL unit (not built into the 61MAX V2); the camera itself provides a multi-interface hot-shoe output for PPK. Do not assume real-time EXIF position without the POS&CTRL unit.

## Highlights

- **Imaging** — Sony IMX455 full-frame back-illuminated CMOS, 61 MP, 9576 × 6388 JPEG stills, MP4 video; Socionext Milbeaut image processor.
- **Lenses** — Non-interchangeable manual fixed-focus options at 35 mm and 50 mm, fixed f/5.6, focusing range 50 m to infinity.
- **Geotagging** — Built-in multi-interface hot-shoe output for PPK. Direct geotagging with Pixhawk requires the ADTi POS&CTRL unit, purchased separately; it is not built in.
- **Video** — Ethernet port for live video stream; HDMI HD video output.
- **Integration** — Full aluminum structure, 67 × 59 × 96 mm, 270 g with lens, 12–28 V DC input.

## Documentation

| Task | Resource |
| --- | --- |
| Compare lens options and check electrical data | [Camera specifications](specifications/adti-61max-v2-specifications.md) |
| Connect to ArduPilot / PX4 and set trigger parameters | [Flight controller connection guide](guides/flight-controller-connection.md) |
| Set camera parameters and view video in QGroundControl | [QGroundControl guide](guides/qgroundcontrol.md) |
| Configure trigger parameters in Mission Planner | [Mission Planner guide](guides/mission-planner.md) |
| Desktop software introduction | [Camera Assistant](software/README.md) |

## Official product page

Specifications in this repository are sourced from the official ADTi
product page: [ADTi 61MP 61MAX V2 Surveyor Mapping Camera](https://www.adti.camera/products/adti-45mp-61s-v2-surveyor-drone-mapping-cameras)

## Power warning

Power the camera from a clean 12–28 V DC (LiPo or Li-ion) supply. Never exceed the
rated voltage range, and avoid noisy, unregulated wall AC-DC adapters.

## Notes / to confirm

- Size/weight/lens data on the page match the 45MAX V2 page — verify they are correct for 61MAX V2; equivalent focal lengths also look inconsistent.
- Trigger interface and QGroundControl camera-control support are not stated on the product page.

[Documentation history](CHANGELOG.md)
