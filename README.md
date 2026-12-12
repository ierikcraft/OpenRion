<div align="center">



# RionSilicon Kryon



**El primer modelo 100% de código abierto de [OpenRion](https://open.rionai.xyz).**  

Familia **RionSilicon** · Desarrollado por [RionAI](https://rionai.xyz)



<p>

  <img src="https://img.shields.io/badge/Familia-RionSilicon-111111?style=flat-square" alt="Familia RionSilicon" />

  <img src="https://img.shields.io/badge/Estado-Disponible-262626?style=flat-square" alt="Disponible" />

  <a href="https://huggingface.co/OpenRion/Kryon"><img src="https://img.shields.io/badge/Hugging_Face-OpenRion%2FKryon-111111?style=flat-square" alt="Hugging Face OpenRion/Kryon" /></a>

  <a href="https://open.rionai.xyz/silicon/kryon/model.html"><img src="https://img.shields.io/badge/Ficha-open.rionai.xyz-262626?style=flat-square" alt="Ficha oficial" /></a>

  <a href="https://rionai.xyz"><img src="https://img.shields.io/badge/RionAI-rionai.xyz-525252?style=flat-square" alt="RionAI" /></a>

</p>



<p>

  <a href="#sobre-rionsilicon-kryon">Sobre Kryon</a> ·

  <a href="#ficha-del-modelo">Ficha</a> ·

  <a href="#descarga-y-uso">Descarga y uso</a> ·

  <a href="#enlaces">Enlaces</a>

</p>



</div>



---



> [!NOTE]

> **RionSilicon Kryon ya está disponible en Hugging Face:** [huggingface.co/OpenRion/Kryon](https://huggingface.co/OpenRion/Kryon)  

> Ficha oficial en la web: [open.rionai.xyz/silicon/kryon/model.html](https://open.rionai.xyz/silicon/kryon/model.html)



---



## Sobre RionSilicon Kryon



**RionSilicon Kryon** es el modelo inaugural de la familia **RionSilicon** y el primer lanzamiento de **OpenRion** ([open.rionai.xyz](https://open.rionai.xyz)), la iniciativa de código abierto de [RionAI](https://rionai.xyz).



Está pensado para ofrecer un modelo propio, transparente y abierto en tareas de texto, razonamiento y código, diseñado para ejecutarse en local sin depender de APIs externas ni servidores cerrados.



---



## Ficha del modelo



| Apartado | Detalle |

| :--- | :--- |

| **Nombre** | `RionSilicon Kryon` |

| **Familia** | `RionSilicon` |

| **Identificador** | `OpenRion/Kryon` |

| **Proyecto** | [OpenRion](https://open.rionai.xyz) (por [RionAI](https://rionai.xyz)) |

| **Estado** | `Disponible` |

| **Disponibilidad** | 100% código abierto |

| **Repositorio Hugging Face** | [huggingface.co/OpenRion/Kryon](https://huggingface.co/OpenRion/Kryon) |

| **Ficha oficial** | [open.rionai.xyz/silicon/kryon/model.html](https://open.rionai.xyz/silicon/kryon/model.html) |



---



## Descarga y uso



### Con Hugging Face CLI



\`\`\`bash

pip install -U huggingface_hub

huggingface-cli download OpenRion/Kryon

\`\`\`



### Con Python (`transformers`)



\`\`\`python

from transformers import AutoTokenizer, AutoModelForCausalLM



model_id = "OpenRion/Kryon"

tokenizer = AutoTokenizer.from_pretrained(model_id)

model = AutoModelForCausalLM.from_pretrained(model_id)

\`\`\`



### Con Git LFS



\`\`\`bash

git lfs install

git clone https://huggingface.co/OpenRion/Kryon

\`\`\`



---



## Enlaces



- **Modelo en Hugging Face:** [huggingface.co/OpenRion/Kryon](https://huggingface.co/OpenRion/Kryon)

- **Ficha de Kryon:** [open.rionai.xyz/silicon/kryon/model.html](https://open.rionai.xyz/silicon/kryon/model.html)

- **OpenRion:** [open.rionai.xyz](https://open.rionai.xyz)

- **RionAI:** [rionai.xyz](https://rionai.xyz)



---



<div align="center">



**RionSilicon Kryon** · Parte de [OpenRion](https://open.rionai.xyz) y [RionAI](https://rionai.xyz)  

[Hugging Face](https://huggingface.co/OpenRion/Kryon) · [open.rionai.xyz](https://open.rionai.xyz) · [rionai.xyz](https://rionai.xyz)



</div>
