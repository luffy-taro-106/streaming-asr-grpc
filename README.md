# Streaming speech recognition over gRPC

A Python client and server for transcribing WAV audio in chunks with NVIDIA Canary 1B Flash. The client sends audio over a bidirectional gRPC stream and prints one transcript per chunk as it arrives.

## How it works

1. The client splits a WAV file into 10-second segments and sends each segment as a protobuf message.
2. The server runs speech recognition with NVIDIA NeMo and returns text on the same stream.
3. The server binds to localhost for a local demo. The first run downloads the model.

## Try it

Use a Linux environment supported by NeMo. A compatible NVIDIA GPU is recommended for faster inference. Install PyTorch for your hardware before installing the project dependencies.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. transcriber.proto
python server.py
```

In a second terminal, activate the same environment and run:

```bash
python client.py /path/to/your-audio.wav
```

Chunks are decoded independently, so words split across chunk boundaries may be transcribed imperfectly.
