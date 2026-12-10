<p align="center"><img src="docs/figures/mark.png" width="64" height="64" alt=""></p>
<h1 align="center">AmodalMate</h1>
<p align="center"><strong>Amodal 3D Completion for Assembly via Mating-Guided Interface Repair</strong></p>
<p align="center">Hongxing Fan · Zhe Huang · Xiaofan Wang · Chaoyan Hu · Lu Sheng</p>
<p align="center">
  <a href="https://huanngzhe.github.io/AmodalMate/"><img src="docs/figures/project.png" height="27" alt="Project page"></a>
  <a href="https://arxiv.org/abs/2612.10420"><img src="docs/figures/paper.png" height="27" alt="Paper on arXiv: 2612.10420"></a>
  <a href="#assembly-film"><img src="docs/figures/film.png" height="27" alt="Watch the 63-second assembly film"></a>
</p>

[![AmodalMate recovers the missing geometry of a three-arm hub, aligns it with its mating shaft, and assembles the pair. The gallery below shows other assemblies.](docs/figures/teaser.webp)](https://huanngzhe.github.io/AmodalMate/#results)

AmodalMate uses a **known mating part** to recover geometry hidden in a single image. In the hub above, the shaft constrains the shape and position of the missing bore. Four agents complete the image, reconstruct the mesh, repair the interface and check the assembled pair without access to the annotated pose.

[Explore 20 assemblies in 3D](https://huanngzhe.github.io/AmodalMate/#results) · [Jump to installation](#installation)

## Method

[![Method overview. Stage 1 completes the image and reconstructs a candidate mesh. Stage 2 locates the mating interface, repairs it, estimates the pose and checks the assembled pair.](docs/figures/method.webp)](docs/figures/method.webp)

## Assembly film

[![Six assemblies in motion. Each sequence starts with the incomplete input, highlights the recovered surface and ends with the two parts fitting together.](docs/figures/assembly-film.webp)](https://huanngzhe.github.io/AmodalMate/video/assembly.mp4)

[Watch in 1080p](https://huanngzhe.github.io/AmodalMate/video/assembly.mp4) · [Download the MP4](https://raw.githubusercontent.com/huanngzhe/AmodalMate/main/docs/media/assembly.mp4) · 1 min 3 sec

## Installation

From a writable checkout on Linux x86-64, use Python 3.10, Git, `bwrap` (bubblewrap), a C++ compiler, `nvidia-smi` and the CUDA 12.4 development toolkit (`nvcc`). Each assigned GPU needs at least 39,000 MiB of memory. Solidification also uses host RAM; its worker limit is 128 GiB.

1. Extract the [Fusion 360 Gallery joint data](docs/resources.md#input-example) and download the [model weights](docs/resources.md#model-downloads) from their publishers. The installer does not download gated assets.
2. Copy the configuration template without overwriting an existing one:

   ```bash
   cp -n .env.example .env
   ```

3. In `.env`, set the absolute data and model paths, the GPU indices, and your controller API base URL (without `/responses`). Use the same GPU index for MM and TRELLIS to release each model after use, or different indices to keep both resident. Set `AMODAL_MATE_MODEL` to a model your provider serves with streaming Responses, images and tool calls. Leave the API key blank to enter it at launch, or export `AMODAL_MATE_API_KEY` in the controller shell.

## Run the included assembly example

From the repository root, run:

```bash
python3.10 main.py --send
```

On first use this installs the [pinned dependencies](tools/install.py), prepares the example, starts the workers, runs preflight and launches all four agents in one terminal. **`--send` authorizes paid controller requests** under the [configured limits](configs/example_defaults.json). The default memory is empty; append `--starter` to use the [four starter notes](configs/starter_memory.json). After an accepted run, the command prints the path to the delivery manifest listing the final `assembly.glb`.

To install without preparing a task or calling the API, use `python3.10 main.py --install-only`. A subsequent launch reuses the installation. The launcher does not overwrite or replay a previous task. See [troubleshooting](docs/troubleshooting.md) if installation or inference stops.

## Code

| Part of the method | Source |
| --- | --- |
| Four-agent workflow | [Role instructions](runtime/native/experiments/mating_constraints_pilot_v1/agent_pilot_v1/stage_supervisor_v1/four_agent_v1/workflow_context_v1.py) · [Controller loop](runtime/core/pipeline_core/execution_loop.py) |
| Image completion | [MM prompt builder](runtime/native/experiments/mating_constraints_pilot_v1/agent_pilot_v1/stage_supervisor_v1/four_agent_v1/mm_prompting.py) · [Inpainting](runtime/native/experiments/mating_constraints_pilot_v1/agent_pilot_v1/stage_supervisor_v1/generation.py#L9) |
| 3D reconstruction | [TRELLIS generation](runtime/native/experiments/mating_constraints_pilot_v1/agent_pilot_v1/stage_supervisor_v1/generation.py#L50) · [Solid preparation](runtime/core/pipeline_core/solid_preparation.py) |
| Mating-guided assembly | [Interface repair review](runtime/core/pipeline_core/staged_repair.py) · [Pose search](runtime/native/experiments/mating_constraints_pilot_v1/agent_pilot_v1/stage_supervisor_v1/four_agent_v1/assembly_compute_v1.py#L159) · [Final visual review](runtime/core/pipeline_core/assembly_display.py) |

## Printed assemblies

![Pairs of physical prints: a concentric ring and seat, an eye and ball joint, and a three-arm hub and shaft.](docs/figures/printed-pairs.jpg)

Each pair shows the printed parts **separately** (left) and **fitted together** (right). [View the physical examples](https://huanngzhe.github.io/AmodalMate/#prints).

## BibTeX

If you find AmodalMate useful for your research, please cite our [arXiv paper](https://arxiv.org/abs/2612.10420). You can also [download the BibTeX entry](./amodalmate.bib).

```bibtex
@misc{fan2026amodalmate,
  title         = {{AmodalMate}: Amodal {3D} Completion for Assembly via Mating-Guided Interface Repair},
  author        = {Fan, Hongxing and Huang, Zhe and Wang, Xiaofan and Hu, Chaoyan and Sheng, Lu},
  year          = {2026},
  eprint        = {2612.10420},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.10420}
}
```

## Acknowledgments

Our image-completion stage builds on [Multi-Agent-Amodal](https://github.com/fanhongxing/Multi-Agent-Amodal/tree/0fbcdccecad365725cd39f0f0ecdbd6c07ebbdf7) (Fan et al., ACM Multimedia 2025). See [third-party notices](THIRD_PARTY_NOTICES.md) for the adapted files and upstream license.

## License

AmodalMate's own code is released under the [MIT License](LICENSE). Third-party code, data and model weights retain their respective licenses. The assembly figures are derived from the Autodesk Fusion 360 Gallery Dataset and are subject to its [non-commercial research terms](licenses/Fusion360Gallery.txt).
