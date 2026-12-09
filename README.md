# Cow Behavior App

A Flutter mobile application for exploring the sensor readings available on a handset in cow-behavior research. The interface includes motion and environmental sensors, such as the accelerometer, gyroscope and ambient light sensor. Availability depends on the device.

## Explore the source

Start with the sensor selection screen in [the Flutter entry point](lib/main.dart). The [sensor definitions](lib/SensorSemantic.dart) show how the application represents measurements. The [package manifest](pubspec.yaml) lists its SDK and dependency constraints.

With a compatible Flutter SDK and a connected device, run `flutter pub get` from the repository root, followed by `flutter run`. The [project website](https://cowbehavior.cloud) provides further context.

## License

The original project code is licensed under [AGPL-3.0-only](LICENSE). Flutter, plugins and other third-party components keep their own licenses.
