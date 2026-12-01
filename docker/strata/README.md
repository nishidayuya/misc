# Strata playground

Run [Strata](https://github.com/Niko1221/Strata), an inference server for large mixture-of-experts Qwen models on a consumer GPU, with Docker Compose.
Strata keeps the model in RAM and VRAM together and serves an OpenAI-compatible API, an Anthropic-compatible API and a chat page on port 8080.

## Requirements

- Linux x86-64 host
- NVIDIA RTX 20, 30, 40 or 50 series card with driver 580 or newer (`nvidia-smi` shows the driver version)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- RAM and disk space for the model (see [Choose a model](#choose-a-model))

Do not run other programs that use a lot of RAM or VRAM at the same time.
Strata pins tens of GB of RAM, so the host swaps if RAM runs short.

## Setup

### GPU access with CDI

`docker-compose.yml` passes the GPU to the container by its [CDI](https://docs.docker.com/build/building/cdi/) name `nvidia.com/gpu=all`.

Install NVIDIA Container Toolkit (Debian / Ubuntu):

```console
$ curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey |
    sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
$ curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list |
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' |
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
$ sudo apt update && sudo apt install nvidia-container-toolkit
```

Generate the CDI spec and check that a container sees the card:

```console
$ sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
$ nvidia-ctk cdi list
$ docker run --rm --device nvidia.com/gpu=all ubuntu:24.04 nvidia-smi -L
```

Generate the CDI spec again after updating the NVIDIA driver.

### Configuration

Copy `.env.example` to `.env` and set a random API key:

```console
$ cp .env.example .env
$ sed -i "s/^API_KEY=.*/API_KEY=$(openssl rand -hex 24)/" .env
```

Every request to Strata must send this key as `Authorization: Bearer <key>`.
The port listens on `127.0.0.1:8080` only. Change it with `STRATA_PORT` in `.env`.

### Where the models are kept

Downloaded models and the packs Strata prepares from them (tens of GB each) are kept in `/data/Strata-data` in the container.
It is the volume `strata-models` by default.
To keep them in a directory on the host, set `STRATA_MODELS_VOLUME` in `.env` to an absolute path (or one starting with `./`):

```sh
STRATA_MODELS_VOLUME=/srv/strata-models
```

The container runs as root, so the files in the directory are owned by root.
The settings and the API key are kept in the volume `strata-data` (`/data`).

## Choose a model

Set `FAMILY` and `MODEL` in `.env`.

| Model | `FAMILY` | `MODEL` | Download | Memory |
| --- | --- | --- | ---: | --- |
| [Qwen3.8-Flash-Next](https://github.com/Niko1221/Strata/blob/v0.2.22/docs/MODELS.md#qwen38-flash-next) IQ2_XS | `qwen` | `IQ2_XS` | about 68 GB | about 39 GB of RAM + VRAM; RAM should hold 35.5 GB of experts plus about 10 GB |
| [Qwen3.6-35B-A3B](https://github.com/Niko1221/Strata/blob/v0.2.22/docs/QWEN36.md) UD-Q4_K_XL | `qwen36` | `UD-Q4_K_XL` | about 23 GB | about 32 GB of RAM |

Qwen3.8-Flash-Next is the model Strata is built for.
Qwen3.6-35B-A3B is smaller; use it when RAM is short.
Other sizes are listed in Strata's [MODELS.md](https://github.com/Niko1221/Strata/blob/v0.2.22/docs/MODELS.md).

To see what a choice would download without starting anything:

```console
$ docker compose run --rm strata strata launch --plan --family qwen36 --model UD-Q4_K_XL
```

## Start and download the model

```console
$ docker compose up -d
$ docker compose logs -f
```

The first start downloads the model into `strata-models` (or `STRATA_MODELS_VOLUME`) and prepares it.
This takes a while; the log shows the progress.
An interrupted download resumes on the next start.

`docker compose ps` shows the container as `healthy` once the model is loaded.

## Use it

Read the API key and the model name:

```console
$ export STRATA_API_KEY=$(sed -n 's/^API_KEY=//p' .env)
$ curl -s http://127.0.0.1:8080/v1/models -H "Authorization: Bearer $STRATA_API_KEY" | jq .
$ export STRATA_MODEL=$(curl -s http://127.0.0.1:8080/v1/models -H "Authorization: Bearer $STRATA_API_KEY" | jq -r '.data[0].id')
```

### Chat page

Open http://127.0.0.1:8080/ in a browser.

### OpenAI-compatible API

The base URL is `http://127.0.0.1:8080/v1`.

```console
$ curl -s http://127.0.0.1:8080/v1/chat/completions \
    -H "Authorization: Bearer $STRATA_API_KEY" \
    -H "Content-Type: application/json" \
    -d "$(jq -n --arg model "$STRATA_MODEL" '{model: $model, messages: [{role: "user", content: "hi, who are you?"}]}')" |
    jq -r '.choices[0].message.content'
```

### Claude Code

The Anthropic-compatible base URL is `http://127.0.0.1:8080`.

```console
$ ANTHROPIC_BASE_URL=http://127.0.0.1:8080 ANTHROPIC_AUTH_TOKEN=$STRATA_API_KEY ANTHROPIC_API_KEY= \
    claude --model "$STRATA_MODEL"
```

`strata connect` writes the settings for OpenCode, Codex CLI, Claude Code and other tools.
It prints the address inside the container (`http://127.0.0.1:8080`); use the published address on the host.

```console
$ docker compose exec strata strata connect claude-code
```

## Switch to another model

Change `FAMILY` and `MODEL` in `.env`, then recreate the container:

```console
$ docker compose up -d
$ docker compose logs -f
```

Strata downloads the new model on its start.
Models downloaded before stay in `strata-models` (or `STRATA_MODELS_VOLUME`), so switching back does not download them again.

## Watch and stop

```console
$ docker compose exec strata strata monitor          # live monitor (q quits it; the server keeps running)
$ docker compose exec strata strata monitor --once   # one snapshot
$ docker compose down                                # stop; the models and the settings stay
$ docker compose down -v                             # stop and delete the volumes strata-data and strata-models
```

`docker compose down` waits up to two minutes for Strata to unload the model.
`docker compose down -v` does not delete a host directory set in `STRATA_MODELS_VOLUME`.

## Update

Change the image tag in `docker-compose.yml`, then:

```console
$ docker compose pull && docker compose up -d
```

## References

- [Niko1221/Strata](https://github.com/Niko1221/Strata)
- [Strata in Docker](https://github.com/Niko1221/Strata/blob/v0.2.22/docs/DOCKER.md)
- [Strata images](https://github.com/Niko1221/Strata/pkgs/container/strata)
- [Which model? Sizes, versions and what fits](https://github.com/Niko1221/Strata/blob/v0.2.22/docs/MODELS.md)
