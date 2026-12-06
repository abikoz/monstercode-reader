# MonsterCode Reader

Read existing MonsterCode symbols from an image and restore their contents without the mobile app, an account, or a network connection.

Download the [0.1.0 preview release](https://github.com/abikoz/monstercode-reader/releases/tag/v0.1.0-preview) for macOS, Windows, or Linux. The release contains the reader, frozen model weights, an example, and the standalone source archive. Choose the archive for your platform and extract it as a complete directory.

```text
monstercode-read INPUT.png OUTPUT
```

On Windows, run `monstercode-read.exe`. The bundled `example/sample.png` should restore the exact contents of `example/sample.txt`. `SHA256SUMS` lets you verify the ZIP files.

The reader and weights are distributed under the [MonsterCode Reader Noncommercial License](LICENSE.txt) in English and Russian. See the release notes for the tested scope and platforms.

## По-русски

Отдельная читалка MonsterCode для macOS, Windows и Linux. Принимает изображение PNG и сохраняет восстановленный файл. Для чтения достаточно программы и весов из ZIP.
