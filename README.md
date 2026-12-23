name: APK
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -o inventario.zip -d proyecto
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - run: gradle -p proyecto assembleRelease
      - run: cp proyecto/app/build/outputs/apk/release/app-release.apk inventario-k-producto.apk
      - run: gh release create v${{ github.run_number }} inventario-k-producto.apk --title "Inventario K Producto ${{ github.run_number }}"
        env:
          GH_TOKEN: ${{ github.token }}
