# PBench-Hardware

Official CAD assemblies and 3D-printable scene fixture models for **PrototypeBench (PBench)**: *Real-World Robot Evaluation with Reproducible Scenes, Automated Scene Switching, and Process Understanding*.

- **Project Page:** https://pbench-team.github.io/PrototypeBench/
- **Simulation Code:** https://github.com/PBench-Team/PBench-VLA-Sim
- **VLM Evaluation Code:** https://github.com/PBench-Team/PBench-VLM
- **Datasets:** [PBench-Real](https://huggingface.co/datasets/PBench/PBench-Real) · [PBench-Sim](https://huggingface.co/datasets/PBench/PBench-Sim) · [PBench-VLM](https://huggingface.co/datasets/PBench/PBench-VLM)

---

## Repository Structure

```text
PBench-Hardware/
├── scene_switching_machine/   # Automated 3-axis tray-switching mechanism (SolidWorks)
│   ├── 总图1.SLDASM            # Top-level master assembly
│   └── *.SLDASM / *.SLDPRT    # Sub-assemblies and component parts
├── scenes/
│   ├── tic_tac_toe/           # Grid placement board & cubes (.step)
│   ├── toaster/               # Modular 3D-printed toaster fixture & bread slices (.step)
│   └── microwave/             # Modular 3D-printed microwave fixture (.step) & tiramisu (.3mf)
├── assets/                    # Reference CAD assembly views
├── LICENSE                    # CC-BY-4.0
└── README.md
```

> **Note on SolidWorks assembly references:** Part filenames inside `scene_switching_machine/` are preserved verbatim (including the top-level master assembly `总图1.SLDASM`) so that all internal SolidWorks relative references resolve cleanly without broken links.

---

## 1. Automated Scene-Switching Mechanism

![Automated Scene-Switching Mechanism](assets/scene_switching.png)

A three-axis, stepper-driven ball-screw mechanism automatically exchanges **450 × 450 mm** modular scene trays between a **3 × 3 storage rack** and a shared **SO-101** robot workspace:

| Specification | Value |
| :--- | :--- |
| Tray size & storage rack | 450 × 450 mm · 3 × 3 rack |
| Lead screw lengths (V / H) | 1100 mm vertical / 1300 mm horizontal (10 mm/rev lead) |
| Theoretical linear resolution | X/Y: 2.78 µm (0.1° step) · Z: 6.25 µm (1600 steps/rev) |
| Software arrival threshold | 0.05 mm |
| Full exchange cycle time | ~130 s (return current tray + deliver next tray) |
| Verified reliability | 180 / 180 uninterrupted exchanges (100%) |

Open `scene_switching_machine/总图1.SLDASM` in SolidWorks to inspect the full assembly.

---

## 2. Modular 3D-Printable Task Scenes

All scene fixtures are designed for standard FDM 3D printing (PLA/PETG) and register onto the modular scene tray via locating pins, while movable objects use recessed base magnets to stay in place during tray transport.

### Toaster Assembly (`scenes/toaster/`, 15 STEP files)

![Toaster CAD Assembly](assets/toaster_cad.png)

- **Enclosure & slots:** `yellow_toaster_body.step`, `blue_top_cover.step`, `black_base_plate.step`, `black_bread_slot.step`
- **Linear lever module:** `black_slider_rail.step`, `grey_slider_shoe.step`, `grey_slider_handle.step`
- **Mutually exclusive button module:** `grey_button_module_frame.step`, `grey_interlock_rocker.step`, `black_left_button.step`, `white_right_button.step`
- **Bread & boxes:** `yellow_bread_piece_left.step`, `yellow_bread_piece_right.step`, `grey_box_bread_1.step`, `grey_box_bread_2.step`

### Microwave Assembly (`scenes/microwave/`, 9 STEP files + 1 3MF file)

![Microwave CAD Assembly](assets/microwave_cad.png)

- **Enclosure & door:** `greenmain_body.step`, `green_roof.step`, `black_back_panel.step`, `red_door.step`, `green_door_hinge_pin.step`
- **Drawer & knob:** `orange_drawer.step`, `black_limit_block.step`, `black_knob_back_plate.step`, `yellow_one_piece_lever_knob.step`
- **Food prop:** `yellow_tiramisu.3mf`

### Grid Placement (`scenes/tic_tac_toe/`, 2 STEP files)

- **Board & pieces:** `grey_tic_tac_toe.step`, `black&white_cube.step`

---

## Citation

If you use these hardware designs or scene models in your research, please cite PrototypeBench:

```bibtex
@article{xia2026prototypebench,
  title   = {PrototypeBench: Real-World Robot Evaluation with Reproducible Scenes,
             Automated Scene Switching, and Process Understanding},
  author  = {Xia, Guoyang and Peng, Kun and Liao, Zeyu and L{\"u}, Chenbo and Yu, Haofu
             and Zhang, Shuwen and Li, Yueyan and Wang, Haibo and Li, Dapeng and Ke, Zundi
             and Cui, Mengke and Li, Guanlin and Ji, Hongjin and Sun, Luoyang and Li, Fengfa
             and Ren, Lei and Wang, Xiaojie and Yuan, Caixia and Feng, Fangxiang},
  journal = {arXiv preprint},
  year    = {2026}
}
```

## License

This hardware and CAD release is licensed under the [Creative Commons Attribution 4.0 International License (CC-BY-4.0)](LICENSE).
