# GainPlugin

Efecto VST3 simple hecho con JUCE: un único parámetro **Gain** que multiplica la señal.

Clone del ejemplo educativo [pas-1](https://github.com/leozimmerman/pas-1) (módulo 4), probado en Linux con Ardour.

## Compilar

Con JUCE al lado del proyecto (`../JUCE`) o indicando la ruta:

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
# o: cmake -B build -DJUCE_PATH=/ruta/a/JUCE -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Si no encuentra JUCE, lo descarga de GitHub. Al terminar, copia el plugin a `~/.vst3/`.

## Usarlo en Ardour

Ardour escanea `~/.vst3` al arrancar (si no aparece: *Edit → Preferences → Plugins → VST → Scan*).
Se inserta como efecto: click derecho en la zona de procesadores de la tira de la pista → *New Plugin* → buscar "GainPlugin".
