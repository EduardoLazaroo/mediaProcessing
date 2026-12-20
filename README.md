# MediaProcessing — Análise multimodal de vídeo com IA

![MediaProcessing — Análise multimodal de vídeo com IA](docs/thumbnail.webp)

Pipeline em Python que decompõe um vídeo em frames e áudio, transcreve a fala, descreve as cenas com GPT-4o Vision, cruza as duas fontes e gera insights, roteiro de narração e áudio TTS, tudo exibido em um dashboard Streamlit.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o%20%7C%20Whisper%20%7C%20TTS-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)](LICENSE)

> Contexto: projeto de estudo desenvolvido em julho/agosto de 2025 para explorar a combinação de visão computacional, reconhecimento de fala e modelos de linguagem multimodais.

## Sobre

O vídeo de entrada segue dois ramos. No visual, o OpenCV salva um frame a cada 30 quadros e cada imagem é descrita pelo GPT-4o Vision. No sonoro, o FFmpeg extrai o áudio em mono a 16 kHz e o Whisper (modelo `base`, local) faz a transcrição, que depois é resumida pelo GPT-4o (resumo, tópicos, sentimentos, personagens).

As duas saídas convergem em uma etapa de compreensão multimodal, que pede ao modelo uma leitura combinada de fala e imagem. Dela saem os artefatos finais: insights educacionais e socioemocionais, um roteiro de narração em três atos e o áudio desse roteiro sintetizado com o TTS da OpenAI.

Cada etapa é um script independente que lê e grava arquivos em `outputs/`. Assim o dashboard funciona só com os artefatos já gerados, sem chamar a API, e cada fase pode ser refeita isoladamente.

![Arquitetura do pipeline](evidencias/arquitetura_pipeline_multimodal.png)

## Funcionalidades

- Extração de frames (OpenCV) e de áudio (FFmpeg)
- Transcrição local com Whisper
- Análise textual da transcrição com GPT-4o (JSON com resumo, tópicos, sentimentos e personagens)
- Descrição visual de cada frame com GPT-4o Vision
- Compreensão multimodal, insights e roteiro de dublagem gerados por GPT-4o
- Narração do roteiro com OpenAI TTS (`tts-1`)
- Dashboard Streamlit com player do vídeo, navegação pelos frames, textos gerados, botão para gerar a narração e botão para reprocessar todas as análises

## Demonstração

Transcrição, análise textual e navegação pelos frames com a descrição gerada:

![Transcrição e frames](docs/screenshots/01-transcricao-e-frames.png)

Compreensão multimodal (fala + imagem):

![Compreensão multimodal](docs/screenshots/02-compreensao-multimodal.png)

Roteiro de narração e player do áudio gerado:

![Dublagem](docs/screenshots/03-dublagem.png)

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | Streamlit |
| Vídeo e frames | OpenCV |
| Áudio | FFmpeg + ffmpeg-python |
| Fala → texto | OpenAI Whisper (local, modelo `base`) |
| Texto e visão | OpenAI GPT-4o / GPT-4o Vision |
| Texto → fala | OpenAI TTS (`tts-1`) |
| Configuração | python-dotenv |

## Estrutura do projeto

```text
mediaProcessing/
├── app.py                        # Dashboard Streamlit
├── main.py                       # Etapas iniciais: frames, áudio, transcrição e análise dos frames
├── extract_frames.py             # 1 frame a cada 30 quadros → outputs/frames/
├── extract_audio.py              # Áudio mono 16 kHz → outputs/audio.mp3
├── transcribe_audio.py           # Whisper → outputs/transcription.txt
├── analyze_transcription.py      # GPT-4o → outputs/analysis.json
├── analyze_frames.py             # GPT-4o Vision → outputs/frames_analysis.json
├── multimodal_understanding.py   # → outputs/multimodal_understanding.json
├── generate_insights.py          # → outputs/insights.json
├── generate_dubbing_script.py    # → outputs/dubbing_script.txt
├── generate_dubbing_audio.py     # TTS → outputs/dubbing_audio.mp3
├── assets/video.mp4              # Vídeo de entrada
├── outputs/                      # Artefatos já gerados (o dashboard abre sem API)
└── evidencias/                   # Diagrama, gráfico de frames/áudio e log de validação
```

## Como executar

### Pré-requisitos

- Python 3.10 ou superior (testado com 3.12)
- [FFmpeg](https://ffmpeg.org/) instalado no sistema
- Chave da API da OpenAI, apenas para regerar as análises

### Instalação

```bash
git clone https://github.com/EduardoLazaroo/mediaProcessing.git
cd mediaProcessing
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

O pacote `openai-whisper` instala o PyTorch. Se for usar só o dashboard com os artefatos existentes, bastam `streamlit` e `Pillow`.

### Variáveis de ambiente

```bash
cp .env.example .env             # e preencha OPENAI_API_KEY
```

### Rodando

```bash
# dashboard (abre em http://localhost:8501)
streamlit run app.py

# pipeline pelo terminal
python main.py                       # frames, áudio, transcrição e análise visual
python analyze_transcription.py
python multimodal_understanding.py
python generate_insights.py
python generate_dubbing_script.py
python generate_dubbing_audio.py
```

As etapas com GPT-4o e TTS consomem créditos da API; a análise visual faz uma chamada por frame (86 no vídeo de exemplo).

## Resultados

Execução com o vídeo de exemplo (`evidencias/log_execucao_real.txt`; frames e áudio conferidos novamente nesta revisão):

| Etapa | Resultado |
|---|---|
| Vídeo de entrada | 640 × 360, 23,98 fps, 2.568 quadros, 107,1 s |
| Frames extraídos | 86 (1 a cada 30 quadros) |
| Áudio extraído | mono 16 kHz, 314 KB |
| Transcrição | 889 caracteres, 167 palavras |
| Narração TTS | 3,56 MB, 3 min 06 s |

![Luminância e canais RGB dos frames ao longo do vídeo](evidencias/decomposicao_multimodal_frames_audio.png)

A transcrição mostra uma limitação do Whisper `base` em trechos cantados: o refrão foi transcrito como "Atona, Matata". Mesmo assim, a etapa multimodal reconstruiu o contexto correto ao cruzar a fala com as descrições visuais.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaroo/)

## Licença

Código distribuído sob a licença MIT. Veja [LICENSE](LICENSE). O vídeo de exemplo e os frames derivados pertencem aos seus respectivos detentores de direitos.
