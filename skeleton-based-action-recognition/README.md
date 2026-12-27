# Skeleton-based action recognition

Papers that give the action class of a sequence of body joints, and the results they report on NTU RGB+D (60 classes) and NTU RGB+D 120: 80 works (77 method papers, 1 comparative study, 2 dataset papers) and 564 values (240 on NTU-RGB-D-120, 324 on NTU-RGB-D-60). 80 works have values; the other 0 are on the task and report only on other datasets, other measures or other settings, as their notes say. No value is checked by a person yet.

Two datasets and one metric are recorded:

1. `NTU-RGB-D-60`: 60 classes, with the cross-subject and the cross-view protocol.
2. `NTU-RGB-D-120`: 120 classes, with the cross-subject and the cross-setup protocol.
3. `accuracy`: the top-1 accuracy over the action classes, in percent.

One model gives up to four values here, one for each protocol of each dataset.

`protocol_stated` starts with three sentences:

1. The protocol: `Cross-subject.` or `Cross-view.` on NTU-RGB-D-60, `Cross-subject.` or `Cross-setup.` on NTU-RGB-D-120. The test people, cameras or setups are not in the training set.
2. The streams whose scores are fused: `Streams: joint.`, `Streams: joint and bone.`, `Streams: joint, bone, joint motion and bone motion.`, `Streams: <as the paper names them>.` or `Streams not stated.` When one network takes several of these inputs at once, the free words say `fused inside one network`.
3. The skeletons: `Kinect 3D skeletons.` (the skeletons of the dataset, also when the paper only says that it uses them), `Estimated 2D poses.` (from a pose estimator on the RGB frames, which the free words name) or `Skeleton source not stated.`

After these sentences come words of the paper on the number of input frames, the number of fused models, text or language supervision in the training, and a self-supervised pretraining.

Two values are comparable only when the dataset, the protocol, the streams and the source of the skeletons agree. The number of fused models changes the values too, so it must be compared as well. A setting that is not stated can be another one, so it does not show that two values are comparable.

Not recorded: top-5 accuracy; Kinetics-Skeleton, NW-UCLA, SBU, PKU-MMD, UAV-Human, FineGYM, SHREC and every other dataset; results that also read RGB, depth or infrared frames at test time; linear evaluation, k-NN and fine-tuning on a part of the labels after a self-supervised pretraining; one-shot, few-shot and zero-shot results; early action prediction. A self-supervised model that is fine-tuned with all the labels is recorded, and the free words say it. A method paper has the values of its final models only, as they stand in the comparison with other methods: the fused result, and the result of one stream when that table has it. Rows of single streams from an ablation table are left out. There are at most four models or settings for each dataset and protocol.

The candidates come from arXiv, Semantic Scholar, OpenAlex and Crossref (2026-12-27): 1,982 titles after the removal of duplicates. The files are the best known methods of the task, then the most cited candidates, then recent ones of 2024 to 2026. For each paper the arXiv copy was read, which can differ from the published version; the notes name the version. What is missing: papers without an arXiv copy (they were not looked up elsewhere) and most papers of the last two years. The open access site of CVPR, ICCV and WACV refuses automated requests, so it was not searched.

| File | Type | Authors | Year | Method | Values | NTU-RGB-D-60 | NTU-RGB-D-120 |
|---|---|---|---|---|---|---|---|
| [`2016-liu-st-lstm`](2016-liu-st-lstm.yaml) | method | Liu et al. | 2016 | ST-LSTM | 2 | 2 |  |
| [`2016-shahroudy-ntu-rgb-d`](2016-shahroudy-ntu-rgb-d.yaml) | dataset | Shahroudy et al. | 2016 |  | 20 | 20 |  |
| [`2017-huang-lienet`](2017-huang-lienet.yaml) | method | Huang et al. | 2017 | LieNet | 2 | 2 |  |
| [`2017-ke-clips-cnn-mtln`](2017-ke-clips-cnn-mtln.yaml) | method | Ke et al. | 2017 | Clips + CNN + MTLN | 2 | 2 |  |
| [`2017-kim-res-tcn`](2017-kim-res-tcn.yaml) | method | Kim and Reiter | 2017 | Res-TCN | 2 | 2 |  |
| [`2017-li-lstm-cnn`](2017-li-lstm-cnn.yaml) | method | Li et al. | 2017 | LSTM+CNN score fusion | 2 | 2 |  |
| [`2017-li-translation-scale-invariant-mapping`](2017-li-translation-scale-invariant-mapping.yaml) | method | Li et al. | 2017 | Translation-Scale Invariant Image Mapping and Multi-Scale Deep CNN | 2 | 2 |  |
| [`2017-li-two-stream-cnn`](2017-li-two-stream-cnn.yaml) | method | Li et al. | 2017 | Two-stream CNN | 2 | 2 |  |
| [`2017-liu-two-stream-3d-cnn`](2017-liu-two-stream-3d-cnn.yaml) | method | Liu et al. | 2017 | Two-stream 3D CNN | 2 | 2 |  |
| [`2017-song-sta-lstm`](2017-song-sta-lstm.yaml) | method | Song et al. | 2017 | STA-LSTM | 2 | 2 |  |
| [`2017-wang-two-stream-rnn`](2017-wang-two-stream-rnn.yaml) | method | Wang and Wang | 2017 | Two-stream RNN | 2 | 2 |  |
| [`2017-zhang-va-lstm`](2017-zhang-va-lstm.yaml) | method | Zhang et al. | 2017 | VA-LSTM | 2 | 2 |  |
| [`2018-li-hcn`](2018-li-hcn.yaml) | method | Li et al. | 2018 | HCN | 2 | 2 |  |
| [`2018-li-indrnn`](2018-li-indrnn.yaml) | method | Li et al. | 2018 | IndRNN | 4 | 4 |  |
| [`2018-li-stgc`](2018-li-stgc.yaml) | method | Li et al. | 2018 | STGC | 4 | 4 |  |
| [`2018-liu-gca-lstm`](2018-liu-gca-lstm.yaml) | method | Liu et al. | 2018 | GCA-LSTM | 4 | 4 |  |
| [`2018-pham-proposed-resnet`](2018-pham-proposed-resnet.yaml) | method | Pham et al. | 2018 | Proposed-ResNet | 2 | 2 |  |
| [`2018-si-sr-tsl`](2018-si-sr-tsl.yaml) | method | Si et al. | 2018 | SR-TSL | 2 | 2 |  |
| [`2018-thakkar-pb-gcn`](2018-thakkar-pb-gcn.yaml) | method | Thakkar and Narayanan | 2018 | PB-GCN | 2 | 2 |  |
| [`2018-xie-mans`](2018-xie-mans.yaml) | method | Xie et al. | 2018 | MANs | 8 | 8 |  |
| [`2018-yan-st-gcn`](2018-yan-st-gcn.yaml) | method | Yan et al. | 2018 | ST-GCN | 2 | 2 |  |
| [`2019-caetano-skelemotion`](2019-caetano-skelemotion.yaml) | method | Caetano et al. | 2019 | SkeleMotion | 16 | 8 | 8 |
| [`2019-caetano-tsrji`](2019-caetano-tsrji.yaml) | method | Caetano et al. | 2019 | TSRJI | 8 | 4 | 4 |
| [`2019-gao-gr-gcn`](2019-gao-gr-gcn.yaml) | method | Gao et al. | 2019 | GR-GCN | 2 | 2 |  |
| [`2019-li-as-gcn`](2019-li-as-gcn.yaml) | method | Li et al. | 2019 | AS-GCN | 2 | 2 |  |
| [`2019-shi-2s-agcn`](2019-shi-2s-agcn.yaml) | method | Shi et al. | 2019 | 2s-AGCN | 2 | 2 |  |
| [`2019-si-agc-lstm`](2019-si-agc-lstm.yaml) | method | Si et al. | 2019 | AGC-LSTM | 6 | 6 |  |
| [`2019-yang-tssi-glan-ssan`](2019-yang-tssi-glan-ssan.yaml) | method | Yang et al. | 2019 | TSSI + GLAN + SSAN | 2 | 2 |  |
| [`2019-zhang-va-fusion`](2019-zhang-va-fusion.yaml) | method | Zhang et al. | 2019 | VA-fusion | 6 | 6 |  |
| [`2019-zheng-arrn-lstm`](2019-zheng-arrn-lstm.yaml) | method | Zheng et al. | 2019 | ARRN-LSTM | 2 | 2 |  |
| [`2020-cho-ts-san`](2020-cho-ts-san.yaml) | method | Cho et al. | 2020 | TS-SAN | 2 | 2 |  |
| [`2020-liu-ms-g3d`](2020-liu-ms-g3d.yaml) | method | Liu et al. | 2020 | MS-G3D | 8 | 6 | 2 |
| [`2020-liu-ntu-rgb-d-120`](2020-liu-ntu-rgb-d-120.yaml) | dataset | Liu et al. | 2020 |  | 20 |  | 20 |
| [`2020-peng-nas-gcn`](2020-peng-nas-gcn.yaml) | method | Peng et al. | 2020 | NAS-based GCN | 2 | 2 |  |
| [`2020-shi-dsta-net`](2020-shi-dsta-net.yaml) | method | Shi et al. | 2020 | DSTA-Net | 4 | 2 | 2 |
| [`2020-shi-ms-aagcn`](2020-shi-ms-aagcn.yaml) | method | Shi et al. | 2020 | MS-AAGCN | 2 | 2 |  |
| [`2020-song-pa-resgcn`](2020-song-pa-resgcn.yaml) | method | Song et al. | 2020 | PA-ResGCN | 16 | 8 | 8 |
| [`2020-ye-dynamic-gcn`](2020-ye-dynamic-gcn.yaml) | method | Ye et al. | 2020 | Dynamic GCN | 4 | 2 | 2 |
| [`2020-zhang-gecnn`](2020-zhang-gecnn.yaml) | method | Zhang et al. | 2020 | GECNN | 6 | 6 |  |
| [`2020-zhang-sgn`](2020-zhang-sgn.yaml) | method | Zhang et al. | 2020 | SGN | 4 | 2 | 2 |
| [`2021-chen-ctr-gcn`](2021-chen-ctr-gcn.yaml) | method | Chen et al. | 2021 | CTR-GCN | 8 | 2 | 6 |
| [`2021-chen-dualhead-net`](2021-chen-dualhead-net.yaml) | method | Chen et al. | 2021 | DualHead-Net | 16 | 8 | 8 |
| [`2021-chen-mst-gcn`](2021-chen-mst-gcn.yaml) | method | Chen et al. | 2021 | MST-GCN | 16 | 8 | 8 |
| [`2021-plizzari-st-tr`](2021-plizzari-st-tr.yaml) | method | Plizzari et al. | 2021 | ST-TR | 16 | 8 | 8 |
| [`2021-song-ra-gcn`](2021-song-ra-gcn.yaml) | method | Song et al. | 2021 | RA-GCN | 8 | 4 | 4 |
| [`2022-duan-dg-stgcn`](2022-duan-dg-stgcn.yaml) | method | Duan et al. | 2022 | DG-STGCN | 16 | 8 | 8 |
| [`2022-duan-poseconv3d`](2022-duan-poseconv3d.yaml) | method | Duan et al. | 2022 | PoseConv3D | 8 | 4 | 4 |
| [`2022-duan-pyskl`](2022-duan-pyskl.yaml) | comparative | Duan et al. | 2022 |  | 24 | 12 | 12 |
| [`2022-li-sym-gnn`](2022-li-sym-gnn.yaml) | method | Li et al. | 2022 | Sym-GNN | 4 | 4 |  |
| [`2022-qiu-sttformer`](2022-qiu-sttformer.yaml) | method | Qiu et al. | 2022 | STTFormer | 4 | 2 | 2 |
| [`2022-wang-tca-gcn`](2022-wang-tca-gcn.yaml) | method | Wang et al. | 2022 | TCA-GCN | 8 | 4 | 4 |
| [`2022-xu-ta-cnn`](2022-xu-ta-cnn.yaml) | method | Xu et al. | 2022 | Ta-CNN | 8 | 4 | 4 |
| [`2022-yang-fgcn`](2022-yang-fgcn.yaml) | method | Yang et al. | 2022 | FGCN | 4 | 2 | 2 |
| [`2022-zhou-hyperformer`](2022-zhou-hyperformer.yaml) | method | Zhou et al. | 2022 | Hyperformer | 8 | 4 | 4 |
| [`2023-huang-skeletongcl`](2023-huang-skeletongcl.yaml) | method | Huang et al. | 2023 | SkeletonGCL | 16 | 8 | 8 |
| [`2023-lee-hd-gcn`](2023-lee-hd-gcn.yaml) | method | Lee et al. | 2023 | HD-GCN | 12 | 6 | 6 |
| [`2023-lee-stc-net`](2023-lee-stc-net.yaml) | method | Lee et al. | 2023 | STC-Net | 12 | 6 | 6 |
| [`2023-mao-mamp`](2023-mao-mamp.yaml) | method | Mao et al. | 2023 | MAMP | 4 | 2 | 2 |
| [`2023-song-efficientgcn`](2023-song-efficientgcn.yaml) | method | Song et al. | 2023 | EfficientGCN | 12 | 6 | 6 |
| [`2023-wang-3mformer`](2023-wang-3mformer.yaml) | method | Wang and Koniusz | 2023 | 3Mformer | 4 | 2 | 2 |
| [`2023-wu-stf-net`](2023-wu-stf-net.yaml) | method | Wu et al. | 2023 | STF-Net | 10 | 8 | 2 |
| [`2023-xiang-gap`](2023-xiang-gap.yaml) | method | Xiang et al. | 2023 | GAP | 16 | 8 | 8 |
| [`2023-yan-skeletonmae`](2023-yan-skeletonmae.yaml) | method | Yan et al. | 2023 | SkeletonMAE | 4 | 2 | 2 |
| [`2023-yang-stream-gcn`](2023-yang-stream-gcn.yaml) | method | Yang et al. | 2023 | Stream-GCN | 10 | 2 | 8 |
| [`2023-zhou-blockgcn`](2023-zhou-blockgcn.yaml) | method | Zhou et al. | 2023 | BlockGCN | 4 | 2 | 2 |
| [`2023-zhou-fr-head`](2023-zhou-fr-head.yaml) | method | Zhou et al. | 2023 | FR Head | 4 | 2 | 2 |
| [`2023-zhu-motionbert`](2023-zhu-motionbert.yaml) | method | Zhu et al. | 2023 | MotionBERT | 2 | 2 |  |
| [`2024-chaudhuri-simba`](2024-chaudhuri-simba.yaml) | method | Chaudhuri and Bhattacharya | 2024 | Simba | 8 | 6 | 2 |
| [`2024-do-skateformer`](2024-do-skateformer.yaml) | method | Do and Kim | 2024 | SkateFormer | 12 | 6 | 6 |
| [`2024-liu-mmcl`](2024-liu-mmcl.yaml) | method | Liu et al. | 2024 | MMCL | 4 | 2 | 2 |
| [`2024-qin-age`](2024-qin-age.yaml) | method | Qin et al. | 2024 | AGE | 16 | 8 | 8 |
| [`2024-qu-llm-ar`](2024-qu-llm-ar.yaml) | method | Qu et al. | 2024 | LLM-AR | 4 | 2 | 2 |
| [`2024-wang-spst-gcn`](2024-wang-spst-gcn.yaml) | method | Wang et al. | 2024 | SpSt-GCN | 4 | 2 | 2 |
| [`2024-wu-freqmixformer`](2024-wu-freqmixformer.yaml) | method | Wu et al. | 2024 | FreqMixFormer | 12 | 6 | 6 |
| [`2025-liu-protogcn`](2025-liu-protogcn.yaml) | method | Liu et al. | 2025 | ProtoGCN | 12 | 6 | 6 |
| [`2025-ray-autoregad-hgformer`](2025-ray-autoregad-hgformer.yaml) | method | Ray et al. | 2025 | AutoregAd-HGformer | 4 | 2 | 2 |
| [`2025-xu-la-gcn`](2025-xu-la-gcn.yaml) | method | Xu et al. | 2025 | LA-GCN | 10 | 2 | 8 |
| [`2025-yang-nonlinear-dependency-hsic`](2025-yang-nonlinear-dependency-hsic.yaml) | method | Yang | 2025 | Non-linear Dependency Modeling with HSIC | 10 | 2 | 8 |
| [`2025-zhou-hyper-gcn`](2025-zhou-hyper-gcn.yaml) | method | Zhou et al. | 2025 | Hyper-GCN | 8 | 4 | 4 |
| [`2026-liu-tskel-mamba`](2026-liu-tskel-mamba.yaml) | method | Liu et al. | 2026 | TSkel-Mamba | 16 | 8 | 8 |
