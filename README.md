# Hugging Face Course Notebooks

Hands-on notebooks from a Hugging Face course. They cover loading pre-trained models, tokenizers and datasets, training and fine-tuning, quantization, and multimodal models.

## Contents

### 1. Accessing pre-trained models

| Notebook | What it covers |
| --- | --- |
| [Accessing Pre-Trained Models](<1.Accessing_Pre_Trained_Models.ipynb>) | Loading GPT-2 directly and through `pipeline` |

### 2. Work with Transformers

| Notebook | What it covers |
| --- | --- |
| [How To Use Transformers](<2. Work with Transformers/How_To_Use_Transformers_updated.ipynb>) | Tokenizers, models, pipelines, embeddings, configs, and saving models |
| [Working With Datasets](<2. Work with Transformers/Working_With_Datasets+(2).ipynb>) | Loading, preprocessing, creating, and uploading datasets |
| [Creating A Tokenizer](<2. Work with Transformers/Creating_A_Tokenizer.ipynb>) | Training a new tokenizer from GPT-2's on Reuters articles |

### 3. Train & fine-tune

| Notebook | What it covers |
| --- | --- |
| [Reuters GPT-2 Model](<3. Train & Finetune/Reuters_GPT2_Model_Updated.ipynb>) | Training a GPT-2 model from a fresh config on Reuters articles |
| [Full Fine-Tuning for Summarization](<3. Train & Finetune/Full_Fine_Tuning_for_Summarization_Updated.ipynb>) | Fine-tuning BART on the SAMSum dialogue dataset |
| [PEFT for Summarization](<3. Train & Finetune/PEFT_For_Summarization_(Updated).ipynb>) | Training a LoRA adapter for the same task |

### 4. Quantization

| Notebook | What it covers |
| --- | --- |
| [Reducing Precision](<4. Quantization - Reduce parameter size/Reducing_Precision.ipynb>) | Accuracy and memory use of different numeric types |
| [Quantizing Falcon](<4. Quantization - Reduce parameter size/Quantizing_Models_Falcon_(Updated).ipynb>) | Loading Falcon-7B in 16-bit, 8-bit, and 4-bit |
| [Fine-Tuning Quantized Falcon](<4. Quantization - Reduce parameter size/Fine_Tuning_Quantized_Model_Falcon+(Updated).ipynb>) | QLoRA fine-tuning of Falcon-7B |

### 5. Multimodal models

| Notebook | What it covers |
| --- | --- |
| [Document QA](<5. Multimodel LLM/Document Quetion/Document_QA_Model_(Updated).ipynb>) | Asking questions about financial statement images with LayoutLM |
| [Image to Text](<5. Multimodel LLM/Image Captioning/Image_to_Text+(2).ipynb>) | Image captioning with Idefics2-8B, plus QLoRA fine-tuning on ScienceQA |

## Running the notebooks

The notebooks were written for [Google Colab](https://colab.research.google.com/), and most install their own dependencies in the first cells.

1. In Colab, choose **File > Open notebook > GitHub** and enter this repository's URL.
2. For notebook 1 and the notebooks in sections 3 and 5, plus the two Falcon notebooks, select a GPU runtime. They were saved with a T4.
3. For section 5, upload the sample images from the notebook's folder to `/content/`.
4. To upload models, tokenizers, or datasets, log in with a Hugging Face token that has write access when `notebook_login()` prompts you. Change `ingeniumacademy/...` upload destinations, such as `hub_model_id`, to your own username.

The custom dataset section of *Working With Datasets* also needs the Reuters-21578 `.sgm` files in `/content/`. They are not included here.
