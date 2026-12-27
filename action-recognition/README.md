# Action recognition

Papers that give one action class to a trimmed video clip, and the results they report on Kinetics-400 and Something-Something V2: 80 works (77 method papers, 2 comparative studies, 1 dataset paper) and 412 values (245 on Kinetics-400, 167 on Something-Something-V2). 78 works have values; the other 2 are on the task and report only on other datasets, other measures or other settings, as their notes say. No value is checked by a person yet.

Two datasets and one metric are recorded:

1. `Kinetics-400`: 400 classes. Many papers write only Kinetics; the value is recorded when the paper is older than the later versions or when its text shows that it means the 400 classes. The free words say it then.
2. `Something-Something-V2`: 174 classes, version 2.
3. `accuracy`: the top-1 accuracy, one class for each video, in percent.

`protocol_stated` starts with three sentences:

1. The split: `Validation set.`, `Test set.` or `Split not stated.` The split counts as named when the paper says where it reports, or when it describes a training and a validation set for this dataset and no test set.
2. The input at test time: `RGB only.`, `RGB and optical flow.` or `Other modalities.` `RGB only.` is also used when the paper mentions no other modality. Motion that a network computes from the RGB frames itself is RGB only. A model that takes object boxes besides the frames has `Other modalities.`
3. The pretraining: `Pretrained on <name>.`, `No pretraining.` or `Pretraining not stated.` The data stand in the order of the training. Self-supervised pretraining is named with its data, and the free words say that it is self-supervised.

After these sentences come words of the paper on the backbone, the input frames, the spatial crops and temporal clips of the test, the input resolution, an ensemble and a frozen backbone.

Two values are comparable only when the dataset, the split, the input at test time and the pretraining agree. The number of frames, the crops and clips of the test and the input resolution change the values too, so they must be compared as well. A setting that is not stated can be another one, so it does not show that two values are comparable.

The videos of Kinetics-400 are links to a public site, and some of them disappear with time. Papers of different years can train and test on different numbers of videos.

Not recorded: top-5 accuracy and the cost of a model; Kinetics-600, Kinetics-700, Mini-Kinetics, Something-Something V1, UCF101, HMDB51, Epic-Kitchens, Diving48 and every other dataset; zero-shot, few-shot and semi-supervised results; linear or attentive probing of a frozen backbone; skeleton input; optical flow as the only input. Adapters and prompts that are trained with the full labels on a frozen backbone are recorded, and the free words say it. A method paper has the values of its final models only, at most four models or settings for each dataset. When there are more, these are the best of the comparison with other methods; when RGB only and two-stream values are both printed, both kinds are kept.

The candidates come from arXiv, Semantic Scholar, OpenAlex and Crossref (2026-12-27): 1,536 titles after the removal of duplicates. The files are the best known methods of the task, then the most cited candidates, then recent ones of 2024 to 2026. For each paper the arXiv copy was read, which can differ from the published version; the notes name the version. What is missing: papers without an arXiv copy (they were not looked up elsewhere) and most papers of the last two years. The open access site of CVPR, ICCV and WACV refuses automated requests, so it was not searched.

| File | Type | Authors | Year | Method | Values | Kinetics-400 | Something-Something-V2 |
|---|---|---|---|---|---|---|---|
| [`2017-carreira-i3d`](2017-carreira-i3d.yaml) | method | Carreira and Zisserman | 2017 | I3D | 4 | 4 |  |
| [`2017-kay-kinetics`](2017-kay-kinetics.yaml) | dataset | Kay et al. | 2017 |  | 4 | 4 |  |
| [`2018-chen-a2-nets`](2018-chen-a2-nets.yaml) | method | Chen et al. | 2018 | A2-Net | 1 | 1 |  |
| [`2018-chen-mf-net`](2018-chen-mf-net.yaml) | method | Chen et al. | 2018 | MF-Net | 1 | 1 |  |
| [`2018-hara-3d-resnets`](2018-hara-3d-resnets.yaml) | comparative | Hara et al. | 2018 |  | 9 | 9 |  |
| [`2018-tran-r2plus1d`](2018-tran-r2plus1d.yaml) | method | Tran et al. | 2018 | R(2+1)D | 4 | 4 |  |
| [`2018-wang-artnet`](2018-wang-artnet.yaml) | method | Wang et al. | 2018 | ARTNet | 4 | 4 |  |
| [`2018-wang-non-local`](2018-wang-non-local.yaml) | method | Wang et al. | 2018 | Non-local Neural Networks | 2 | 2 |  |
| [`2018-xie-s3d-g`](2018-xie-s3d-g.yaml) | method | Xie et al. | 2018 | S3D-G | 2 | 2 |  |
| [`2018-zhou-trn`](2018-zhou-trn.yaml) | method | Zhou et al. | 2018 | TRN | 4 |  | 4 |
| [`2018-zolfaghari-eco`](2018-zolfaghari-eco.yaml) | method | Zolfaghari et al. | 2018 | ECO | 1 | 1 |  |
| [`2019-feichtenhofer-slowfast`](2019-feichtenhofer-slowfast.yaml) | method | Feichtenhofer et al. | 2019 | SlowFast | 4 | 4 |  |
| [`2019-ghadiyaram-ig-kinetics-pretraining`](2019-ghadiyaram-ig-kinetics-pretraining.yaml) | method | Ghadiyaram et al. | 2019 | R(2+1)D pre-trained on IG-Kinetics-65M | 4 | 4 |  |
| [`2019-jiang-stm`](2019-jiang-stm.yaml) | method | Jiang et al. | 2019 | STM | 5 | 1 | 4 |
| [`2019-lin-tsm`](2019-lin-tsm.yaml) | method | Lin et al. | 2019 | TSM | 9 | 4 | 5 |
| [`2019-qiu-lgd`](2019-qiu-lgd.yaml) | method | Qiu et al. | 2019 | LGD | 2 | 2 |  |
| [`2019-tran-csn`](2019-tran-csn.yaml) | method | Tran et al. | 2019 | CSN | 4 | 4 |  |
| [`2019-wang-tsn`](2019-wang-tsn.yaml) | method | Wang et al. | 2019 | TSN | 0 |  |  |
| [`2020-duan-omnisource`](2020-duan-omnisource.yaml) | method | Duan et al. | 2020 | OmniSource | 4 | 4 |  |
| [`2020-feichtenhofer-x3d`](2020-feichtenhofer-x3d.yaml) | method | Feichtenhofer | 2020 | X3D | 4 | 4 |  |
| [`2020-kwon-motionsqueeze`](2020-kwon-motionsqueeze.yaml) | method | Kwon et al. | 2020 | MotionSqueeze | 6 | 2 | 4 |
| [`2020-li-tea`](2020-li-tea.yaml) | method | Li et al. | 2020 | TEA | 6 | 4 | 2 |
| [`2020-liu-teinet`](2020-liu-teinet.yaml) | method | Liu et al. | 2020 | TEINet | 9 | 2 | 7 |
| [`2020-wang-corrnet`](2020-wang-corrnet.yaml) | method | Wang et al. | 2020 | CorrNet | 3 | 3 |  |
| [`2020-yang-tpn`](2020-yang-tpn.yaml) | method | Yang et al. | 2020 | TPN | 5 | 3 | 2 |
| [`2021-arnab-vivit`](2021-arnab-vivit.yaml) | method | Arnab et al. | 2021 | ViViT | 5 | 4 | 1 |
| [`2021-bertasius-timesformer`](2021-bertasius-timesformer.yaml) | method | Bertasius et al. | 2021 | TimeSformer | 6 | 3 | 3 |
| [`2021-bulat-x-vit`](2021-bulat-x-vit.yaml) | method | Bulat et al. | 2021 | X-ViT | 6 | 2 | 4 |
| [`2021-chen-deep-analysis`](2021-chen-deep-analysis.yaml) | comparative | Chen et al. | 2021 |  | 12 | 7 | 5 |
| [`2021-fan-mvit`](2021-fan-mvit.yaml) | method | Fan et al. | 2021 | MViT | 8 | 4 | 4 |
| [`2021-kondratyuk-movinet`](2021-kondratyuk-movinet.yaml) | method | Kondratyuk et al. | 2021 | MoViNet | 8 | 4 | 4 |
| [`2021-liu-tanet`](2021-liu-tanet.yaml) | method | Liu et al. | 2021 | TANet | 7 | 4 | 3 |
| [`2021-neimark-vtn`](2021-neimark-vtn.yaml) | method | Neimark et al. | 2021 | VTN | 4 | 4 |  |
| [`2021-patrick-motionformer`](2021-patrick-motionformer.yaml) | method | Patrick et al. | 2021 | Motionformer | 6 | 3 | 3 |
| [`2021-ryoo-tokenlearner`](2021-ryoo-tokenlearner.yaml) | method | Ryoo et al. | 2021 | TokenLearner | 4 | 4 |  |
| [`2021-sharir-stam`](2021-sharir-stam.yaml) | method | Sharir et al. | 2021 | STAM | 2 | 2 |  |
| [`2021-wang-action-net`](2021-wang-action-net.yaml) | method | Wang et al. | 2021 | ACTION-Net | 4 |  | 4 |
| [`2021-wang-actionclip`](2021-wang-actionclip.yaml) | method | Wang et al. | 2021 | ActionCLIP | 2 | 2 |  |
| [`2021-wang-tdn`](2021-wang-tdn.yaml) | method | Wang et al. | 2021 | TDN | 8 | 4 | 4 |
| [`2021-yuan-florence`](2021-yuan-florence.yaml) | method | Yuan et al. | 2021 | Florence | 1 | 1 |  |
| [`2021-zhang-cover`](2021-zhang-cover.yaml) | method | Zhang et al. | 2021 | CoVeR | 7 | 3 | 4 |
| [`2021-zhang-tokshift`](2021-zhang-tokshift.yaml) | method | Zhang et al. | 2021 | TokShift | 4 | 4 |  |
| [`2021-zhang-vidtr`](2021-zhang-vidtr.yaml) | method | Zhang et al. | 2021 | VidTr | 6 | 4 | 2 |
| [`2022-chen-adaptformer`](2022-chen-adaptformer.yaml) | method | Chen et al. | 2022 | AdaptFormer | 4 |  | 4 |
| [`2022-feichtenhofer-mae-st`](2022-feichtenhofer-mae-st.yaml) | method | Feichtenhofer et al. | 2022 | MAE | 8 | 4 | 4 |
| [`2022-herzig-orvit`](2022-herzig-orvit.yaml) | method | Herzig et al. | 2022 | ORViT | 3 |  | 3 |
| [`2022-li-mvitv2`](2022-li-mvitv2.yaml) | method | Li et al. | 2022 | MViTv2 | 7 | 3 | 4 |
| [`2022-li-uniformerv2`](2022-li-uniformerv2.yaml) | method | Li et al. | 2022 | UniFormerV2 | 8 | 4 | 4 |
| [`2022-lin-evl`](2022-lin-evl.yaml) | method | Lin et al. | 2022 | EVL | 8 | 4 | 4 |
| [`2022-liu-swin-transformer-v2`](2022-liu-swin-transformer-v2.yaml) | method | Liu et al. | 2022 | Swin Transformer V2 | 1 | 1 |  |
| [`2022-liu-video-swin-transformer`](2022-liu-video-swin-transformer.yaml) | method | Liu et al. | 2022 | Video Swin Transformer | 5 | 4 | 1 |
| [`2022-ni-x-clip`](2022-ni-x-clip.yaml) | method | Ni et al. | 2022 | X-CLIP | 4 | 4 |  |
| [`2022-pan-st-adapter`](2022-pan-st-adapter.yaml) | method | Pan et al. | 2022 | ST-Adapter | 8 | 4 | 4 |
| [`2022-tong-videomae`](2022-tong-videomae.yaml) | method | Tong et al. | 2022 | VideoMAE | 8 | 4 | 4 |
| [`2022-wang-bevt`](2022-wang-bevt.yaml) | method | Wang et al. | 2022 | BEVT | 4 | 2 | 2 |
| [`2022-wang-internvideo`](2022-wang-internvideo.yaml) | method | Wang et al. | 2022 | InternVideo | 3 | 2 | 1 |
| [`2022-wei-maskfeat`](2022-wei-maskfeat.yaml) | method | Wei et al. | 2022 | MaskFeat | 6 | 4 | 2 |
| [`2022-yan-mtv`](2022-yan-mtv.yaml) | method | Yan et al. | 2022 | MTV | 6 | 4 | 2 |
| [`2023-girdhar-omnimae`](2023-girdhar-omnimae.yaml) | method | Girdhar et al. | 2023 | OmniMAE | 8 | 4 | 4 |
| [`2023-li-umt`](2023-li-umt.yaml) | method | Li et al. | 2023 | UMT | 8 | 4 | 4 |
| [`2023-li-uniformer`](2023-li-uniformer.yaml) | method | Li et al. | 2023 | UniFormer | 8 | 4 | 4 |
| [`2023-liu-stan`](2023-liu-stan.yaml) | method | Liu et al. | 2023 | STAN | 6 | 3 | 3 |
| [`2023-piergiovanni-tubevit`](2023-piergiovanni-tubevit.yaml) | method | Piergiovanni et al. | 2023 | TubeViT | 4 | 3 | 1 |
| [`2023-qing-dist`](2023-qing-dist.yaml) | method | Qing et al. | 2023 | DiST | 8 | 4 | 4 |
| [`2023-ryali-hiera`](2023-ryali-hiera.yaml) | method | Ryali et al. | 2023 | Hiera | 7 | 4 | 3 |
| [`2023-tu-ila`](2023-tu-ila.yaml) | method | Tu et al. | 2023 | ILA | 8 | 4 | 4 |
| [`2023-wang-mvd`](2023-wang-mvd.yaml) | method | Wang et al. | 2023 | MVD | 8 | 4 | 4 |
| [`2023-wang-videomae-v2`](2023-wang-videomae-v2.yaml) | method | Wang et al. | 2023 | VideoMAE V2 | 6 | 4 | 2 |
| [`2023-wasim-vita-clip`](2023-wasim-vita-clip.yaml) | method | Wasim et al. | 2023 | Vita-CLIP | 4 | 3 | 1 |
| [`2023-wu-text4vis`](2023-wu-text4vis.yaml) | method | Wu et al. | 2023 | Text4Vis | 2 | 2 |  |
| [`2023-xu-mplug-2`](2023-xu-mplug-2.yaml) | method | Xu et al. | 2023 | mPLUG-2 | 2 | 2 |  |
| [`2023-yang-aim`](2023-yang-aim.yaml) | method | Yang et al. | 2023 | AIM | 8 | 4 | 4 |
| [`2024-kim-tc-clip`](2024-kim-tc-clip.yaml) | method | Kim et al. | 2024 | TC-CLIP | 1 | 1 |  |
| [`2024-li-videomamba`](2024-li-videomamba.yaml) | method | Li et al. | 2024 | VideoMamba | 8 | 4 | 4 |
| [`2024-salehi-sigma`](2024-salehi-sigma.yaml) | method | Salehi et al. | 2024 | SIGMA | 7 | 3 | 4 |
| [`2024-wang-internvideo2`](2024-wang-internvideo2.yaml) | method | Wang et al. | 2024 | InternVideo2 | 8 | 4 | 4 |
| [`2025-patraucean-trecvit`](2025-patraucean-trecvit.yaml) | method | Pătrăucean et al. | 2025 | TRecViT | 3 | 1 | 2 |
| [`2025-wang-uni-adafocus`](2025-wang-uni-adafocus.yaml) | method | Wang et al. | 2025 | Uni-AdaFocus | 8 | 4 | 4 |
| [`2026-wang-internvideo-next`](2026-wang-internvideo-next.yaml) | method | Wang et al. | 2026 | InternVideo-Next | 0 |  |  |
| [`2026-zhuang-emim`](2026-zhuang-emim.yaml) | method | Zhuang et al. | 2026 | EMIM | 6 | 3 | 3 |
