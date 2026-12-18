# Copia de reserva de los módulos de Cervix

Archivos que **LQTAC Writers** descarga para los módulos opcionales de su asistente, Cervix: conversación e imágenes. El programa los baja de aquí solo si su origen deja de estar disponible.

Antes de instalarlos, el programa comprueba la huella SHA-256 de cada archivo, que lleva fijada en su manifiesto. Los archivos de más de 2 GB están divididos en trozos (`.001`, `.002`…) que el programa vuelve a unir.

Cada versión (`cervix-<versión>`) corresponde a una versión del manifiesto. Los archivos están en **Releases**; este repositorio no contiene código.

## Origen y licencias

| Parte | Origen | Licencia |
|---|---|---|
| Conversación | [OpenVINO/Qwen3.5-4B-int4-ov](https://huggingface.co/OpenVINO/Qwen3.5-4B-int4-ov) | Apache 2.0 |
| Imágenes | [OpenVINO/FLUX.2-klein-4B-int4-ov](https://huggingface.co/OpenVINO/FLUX.2-klein-4B-int4-ov) | Apache 2.0 |
| Motor | Python embebido ([python.org](https://www.python.org)), OpenVINO, OpenVINO GenAI y OpenVINO Tokenizers ([openvinotoolkit](https://github.com/openvinotoolkit)), NumPy ([numpy.org](https://numpy.org)) | PSF, Apache 2.0 y BSD-3-Clause |

Texto de la licencia Apache 2.0: <https://www.apache.org/licenses/LICENSE-2.0>. Los archivos se redistribuyen sin modificar.
