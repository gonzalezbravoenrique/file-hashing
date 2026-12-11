# Cómo calcular y verificar hashes de archivos en Linux

Un archivo de cuatro bytes basta para ver cómo funciona una comprobación de integridad. En este laboratorio, dos copias de `saludo.txt` contienen `hola` y `Hola`. Puedes calcular sus huellas y comprobar ambas contra la referencia del original.

[Reproducir la prueba](#reproducir-la-prueba) · [Verificar una carpeta](#verificar-una-carpeta) · [Elegir un algoritmo](#elegir-un-algoritmo) · [Guías de análisis](#guías-de-análisis)

<picture>
  <source media="(max-width: 640px)" srcset="assets/comparacion-sha256-movil.svg">
  <img src="assets/comparacion-sha256.svg" alt="Al pasar de hola a Hola, el primer byte cambia de 68 a 48 en hexadecimal. Difiere un solo bit de entrada. En las dos huellas SHA-256 difieren 138 de las 256 posiciones.">
</picture>

Cada casilla compara un bit en la misma posición de los dos SHA-256. El mapa se lee por filas, empezando por el bit más significativo. [Archivos y referencia de la prueba](ejemplos/).

## Reproducir la prueba

Desde la raíz del repositorio, calcula las dos huellas con `sha256sum` en Linux. Ambos archivos tienen cuatro bytes y carecen de salto de línea final.

```bash
sha256sum ejemplos/original/saludo.txt ejemplos/modificado/saludo.txt
```

```text
b221d9dbb083a7f33428d7c2a3c3198ae925614d70210e28716ccaa7cd4ddb79  ejemplos/original/saludo.txt
e633f4fc79badea1dc5db970cf397c8248bac47cc3acf9915ba60b5d76b0e88f  ejemplos/modificado/saludo.txt
```

El manifiesto guarda el SHA-256 del original y el nombre `saludo.txt`. Al comprobarlo desde cada carpeta, aplicas la misma referencia a las dos copias. [Abrir el manifiesto SHA256SUMS](ejemplos/SHA256SUMS).

```bash
(cd ejemplos/original && LC_ALL=C sha256sum -c ../SHA256SUMS)
(cd ejemplos/modificado && LC_ALL=C sha256sum -c ../SHA256SUMS)
```

| Copia | Resultado para el archivo | Código de salida |
| --- | --- | ---: |
| [Original · `hola`](ejemplos/original/saludo.txt) | `saludo.txt: OK` | `0` |
| [Modificada · `Hola`](ejemplos/modificado/saludo.txt) | `saludo.txt: FAILED` | `1` |

El segundo resultado es el esperado. El contenido difiere de la referencia aunque el nombre y el tamaño coincidan.

## Verificar una carpeta

Para crear un inventario propio, guarda el manifiesto fuera de la carpeta examinada. Este ejemplo recorre los archivos regulares de `ejemplos/original`, incluidos los de sus subdirectorios, y escribe la referencia en la raíz del repositorio.

```bash
find ./ejemplos/original -type f -exec sha256sum -- {} + > SHA256SUMS.local
```

Conserva esa referencia. Para comprobar los archivos más adelante, ejecuta desde la misma raíz la siguiente orden.

```bash
LC_ALL=C sha256sum -c SHA256SUMS.local
```

La comprobación cubre las rutas guardadas en el manifiesto. Para detectar archivos añadidos después, compara también el inventario de nombres. [Manual de `sha256sum` en español](https://manpages.debian.org/trixie/manpages-es/sha256sum.1.es.html).

## Elegir un algoritmo

| Algoritmo | Dígitos hexadecimales | Comando desde `ejemplos/original/` |
| --- | ---: | --- |
| MD5 | 32 | `md5sum saludo.txt` |
| SHA-1 | 40 | `sha1sum saludo.txt` |
| **SHA-256** | **64** | `sha256sum saludo.txt` |
| SHA-512 | 128 | `sha512sum saludo.txt` |

Para verificar una descarga, compara el archivo con una huella publicada por su editor a través de un canal de confianza. SHA-256 y SHA-512 son opciones de la familia SHA-2. Reserva MD5 y SHA-1 para referencias históricas cuando necesites consultar catálogos existentes. [Política del NIST sobre funciones hash](https://csrc.nist.gov/projects/hash-functions/nist-policy-on-hash-functions) · [Consideraciones sobre MD5](https://www.rfc-editor.org/rfc/rfc6151.html).

## Guías de análisis

| Pregunta | Guía del repositorio |
| --- | --- |
| ¿Qué algoritmos podrían producir una cadena con esta longitud y formato? | [Identificación de hashes](hash-identification.md) |
| ¿Qué ejecutables de Windows comparten un patrón de importaciones? | [Imphash](imphash.md) |
| ¿Coincide el contenido cubierto por Authenticode en dos ejecutables PE? | [Authentihash](authentihash.md) |
| ¿Qué archivos presentan suficiente similitud como para revisarlos juntos? | [ssdeep](ssdeep.md) |

La longitud permite proponer algoritmos candidatos. Para confirmar cuál se utilizó, consulta cómo se produjo la huella. En ssdeep, el resultado es una puntuación ponderada de similitud. La opción `-m` compara archivos con firmas guardadas y `-k` compara listas de firmas previamente calculadas. [Manual de ssdeep](https://ssdeep-project.github.io/ssdeep/usage.html).

### Consultar una huella en VirusTotal

Pega el SHA-256 en el buscador de VirusTotal. Si la plataforma ya conoce el archivo, puedes revisar las detecciones y el contexto de su ficha. La valoración del archivo requiere interpretar esas evidencias. [Buscar en VirusTotal](https://www.virustotal.com/gui/home/search) · [Documentación de la consulta por hash](https://docs.virustotal.com/reference/file-info).

<details>
<summary>Inspeccionar el archivo desde la terminal</summary>

`file` describe el tipo de archivo, `strings` muestra las cadenas imprimibles y `xxd` permite comprobar sus bytes en hexadecimal.

```bash
file ejemplos/original/saludo.txt
strings ejemplos/original/saludo.txt
xxd -g 1 ejemplos/original/saludo.txt
```

</details>
