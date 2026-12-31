Braindecode package version: 2.2.0dev0

Documentation scope: https://braindecode.org/dev/

Source commit: [b06d778f7f9755b64c0f74b4b7be9e83f13c532c](https://github.com/braindecode/braindecode/tree/b06d778f7f9755b64c0f74b4b7be9e83f13c532c)

Canonical HTML: [API and model input conventions](https://braindecode.org/dev/api.html)

---

<a id="api-reference"></a>

<a id="module-braindecode"></a>

<a id="braindecode-api-reference"></a>

# Braindecode API Reference

<!-- !! processed by numpydoc !! -->

<a id="models"></a>

## Models

All architectures in Braindecode are implemented as PyTorch [`torch.nn.Module`](https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html#torch.nn.Module)
classes for classification, regression, sleep staging, seizure detection, and
representation learning across EEG, iEEG, MEG, fNIRS, and sEMG.

You can [export any model in the catalog to ONNX](#onnx-export) and run it with
ONNX Runtime on devices without PyTorch.

Every model uses standardized signal-geometry parameters:

-  `n_outputs`: Number of labels or outputs of the model.
-  `n_chans`: Number of EEG channels.
-  `n_times`: Number of time points of the input window.
-  `sfreq`: Sampling frequency of the EEG recordings.
- (/ ) `input_window_seconds`: Length of the input window in
  seconds.
-  `chs_info`: Information about each individual EEG channel. Refer
  to [`mne.Info`](https://mne.tools/stable/generated/mne.Info.html#mne.Info) (see its `"chs"` field for details).

All the models assume that the input data is a 3D tensor of shape `(batch_size,
n_chans, n_times)`, and some models also accept a 4D tensor of shape `(batch_size,
n_chans, n_times, n_epochs)`, in case of cropped model.

All the models are implemented as subclasses of
[`EEGModuleMixin`](generated/braindecode.models.EEGModuleMixin.html#braindecode.models.EEGModuleMixin), which is a base class for all EEG models
in Braindecode. The [`EEGModuleMixin`](generated/braindecode.models.EEGModuleMixin.html#braindecode.models.EEGModuleMixin) class provides a common
interface for all EEG models and can derive variable names when needed.

#### IMPORTANT
**Hugging Face Hub Integration**

All models in braindecode naturally possess the capability to push and pull from the
Hugging Face Hub through inheritance from
[`PyTorchModelHubMixin`](https://huggingface.co/docs/huggingface_hub/main/en/package_reference/mixins#huggingface_hub.PyTorchModelHubMixin). This allows you to:

- **Load pre-trained models** from the Hub using
  `Model.from_pretrained("repo_id")`
- **Share your trained models** with the community using
  `model.push_to_hub("repo_id")`
- **Version control your models** with git-like versioning on the Hub

To enable this functionality, install braindecode with Hub support:

```default
pip install "braindecode[hub]"
```

**Available pre-trained models:**

Some models have pre-trained weights available on the Hugging Face Hub or are
compatible with released checkpoints:

- [`AXON`](generated/braindecode.models.AXON.html#braindecode.models.AXON) - Axis-factorized EEG foundation model with pre-trained weights
- [`BaRISTA`](generated/braindecode.models.BaRISTA.html#braindecode.models.BaRISTA) - Multi-scale spatial intracranial EEG foundation model with
  pre-trained weights
- [`BBL`](generated/braindecode.models.BBL.html#braindecode.models.BBL) - MEG foundation encoder from *The Brain’s Bitter Lesson* with
  pre-trained weights
- [`BENDR`](generated/braindecode.models.BENDR.html#braindecode.models.BENDR) - Foundation model with pre-trained weights
- [`BIOT`](generated/braindecode.models.BIOT.html#braindecode.models.BIOT) - Foundation model with pre-trained weights
- [`BrainBERT`](generated/braindecode.models.BrainBERT.html#braindecode.models.BrainBERT) - Intracranial (sEEG/iEEG) foundation model with pre-trained
  weights
- [`BrainOF`](generated/braindecode.models.BrainOF.html#braindecode.models.BrainOF) - EEG, MEG and fMRI foundation model for any channel count and
  window length, with pre-trained weights
- [`BrainOmni`](generated/braindecode.models.BrainOmni.html#braindecode.models.BrainOmni) and [`BrainTokenizer`](generated/braindecode.models.BrainTokenizer.html#braindecode.models.BrainTokenizer) - Unified EEG/MEG foundation model
  and sensor-conditioned tokenizer with pre-trained weights
- [`Brant`](generated/braindecode.models.Brant.html#braindecode.models.Brant) - Intracranial (sEEG/ECoG) foundation model with pre-trained
  weights
- [`CBraMod`](generated/braindecode.models.CBraMod.html#braindecode.models.CBraMod) - Criss-Cross Transformer model with pre-trained weights
- [`CodeBrain`](generated/braindecode.models.CodeBrain.html#braindecode.models.CodeBrain) - Scalable EEG pre-training with temporal and spectral code
  prediction
- [`CORTEG`](generated/braindecode.models.CORTEG.html#braindecode.models.CORTEG) - ST-EEGFormer adapted to intracranial ECoG by electrode position,
  with a high-gamma token stream
- [`CSBrain`](generated/braindecode.models.CSBrain.html#braindecode.models.CSBrain) - Cross-scale spatiotemporal brain foundation model with
  structured sparse attention
- [`DIVER1`](generated/braindecode.models.DIVER1.html#braindecode.models.DIVER1) - Any-variate EEG and intracranial foundation model with
  pre-trained weights
- [`DuIN`](generated/braindecode.models.DuIN.html#braindecode.models.DuIN) - Subject-adaptive sEEG masked-autoencoder model with pre-trained
  weights
- [`EEGDINO`](generated/braindecode.models.EEGDINO.html#braindecode.models.EEGDINO) - Self-distillation EEG foundation model with pre-trained weights
- [`EEGPT`](generated/braindecode.models.EEGPT.html#braindecode.models.EEGPT) - Pretrained transformer for universal EEG
- [`EpiNT`](generated/braindecode.models.EpiNT.html#braindecode.models.EpiNT) - Channel-independent epilepsy EEG/iEEG foundation model compatible
  with released weights
- [`GeoNIRS`](generated/braindecode.models.GeoNIRS.html#braindecode.models.GeoNIRS) - Geometry-conditioned fNIRS foundation model with pre-trained
  weights
- [`UniversalBrainModel`](generated/braindecode.models.UniversalBrainModel.html#braindecode.models.UniversalBrainModel) - EEG, MEG, iEEG, fNIRS and fMRI encoder with patch
  and register tokens.
- [`Guetschel2026`](generated/braindecode.models.Guetschel2026.html#braindecode.models.Guetschel2026) - 58 MAE/JEPA encoders sharing one backbone, from the EEG
  masking-geometry study
- [`JungMAE`](generated/braindecode.models.JungMAE.html#braindecode.models.JungMAE) - Masked autoencoder for fNIRS with pre-trained weights
- [`Labram`](generated/braindecode.models.Labram.html#braindecode.models.Labram) - Large Brain Model with pre-trained weights
- [`LUNA`](generated/braindecode.models.LUNA.html#braindecode.models.LUNA) - Universal EEG embedding model with pre-trained weights
- [`MAPA`](generated/braindecode.models.MAPA.html#braindecode.models.MAPA) - Masked autoencoder for intracranial EEG with anatomical priors
- [`MEGGPT`](generated/braindecode.models.MEGGPT.html#braindecode.models.MEGGPT) - Source-space causal MEG foundation model with pre-trained
  weights
- [`MEGXL`](generated/braindecode.models.MEGXL.html#braindecode.models.MEGXL) - Long-context criss-cross MEG foundation model with pre-trained
  weights
- [`MIRepNet`](generated/braindecode.models.MIRepNet.html#braindecode.models.MIRepNet) - Motor-imagery pre-trained model
- [`MtReNIRS`](generated/braindecode.models.MtReNIRS.html#braindecode.models.MtReNIRS) - Montage-aware rotary-transformer fNIRS foundation model with
  pre-trained weights
- [`MVPFormer`](generated/braindecode.models.MVPFormer.html#braindecode.models.MVPFormer) - Multi-scale wavelet intracranial EEG foundation model
  compatible with released weights
- [`NeuroPose`](generated/braindecode.models.NeuroPose.html#braindecode.models.NeuroPose) - sEMG-to-hand-pose encoder-decoder with pre-trained weights
- [`NeuroRVQ`](generated/braindecode.models.NeuroRVQ.html#braindecode.models.NeuroRVQ) - Multi-scale biosignal tokenizer foundation model
- [`NeuroRVQTokenizer`](generated/braindecode.models.NeuroRVQTokenizer.html#braindecode.models.NeuroRVQTokenizer) - Residual vector quantization EEG tokenizer
- [`NICE`](generated/braindecode.models.NICE.html#braindecode.models.NICE) - Contrastive EEG/MEG image-decoding encoder compatible with
  released weights
- [`PopulationTransformer`](generated/braindecode.models.PopulationTransformer.html#braindecode.models.PopulationTransformer) - Self-supervised intracranial population
  transformer (PopT) with pre-trained weights
- [`Pratibha2`](generated/braindecode.models.Pratibha2.html#braindecode.models.Pratibha2) - Dense-attention EEG foundation model with pre-trained weights
- [`REVE`](generated/braindecode.models.REVE.html#braindecode.models.REVE) - EEG foundation model with pre-trained weights
- [`SAMBA`](generated/braindecode.models.SAMBA.html#braindecode.models.SAMBA) - Coordinate-driven Mamba-2 EEG foundation model with pre-trained
  weights
- [`SignalJEPA`](generated/braindecode.models.SignalJEPA.html#braindecode.models.SignalJEPA) - Self-supervised learning model with pre-trained weights
- [`SleepFM`](generated/braindecode.models.SleepFM.html#braindecode.models.SleepFM) and [`SleepFMStager`](generated/braindecode.models.SleepFMStager.html#braindecode.models.SleepFMStager) - Multimodal PSG foundation encoder
  and token-wise sleep-staging model compatible with the authors’ CC BY-NC
  checkpoints
- [`STEEGFormer`](generated/braindecode.models.STEEGFormer.html#braindecode.models.STEEGFormer) - ViT-MAE EEG foundation model with braindecode-format
  re-hosted weights
- [`TFMTokenizer`](generated/braindecode.models.TFMTokenizer.html#braindecode.models.TFMTokenizer) - Time-frequency motif EEG tokenizer with pre-trained
  weights
- [`TinyMyo`](generated/braindecode.models.TinyMyo.html#braindecode.models.TinyMyo) - Small sEMG foundation model with pre-trained weights
- [`VEMG2Pose`](generated/braindecode.models.VEMG2Pose.html#braindecode.models.VEMG2Pose) - Streaming sEMG-to-hand-pose model with pre-trained weights
- [`ZUNA`](generated/braindecode.models.ZUNA.html#braindecode.models.ZUNA) - Montage-agnostic EEG foundation model with pre-trained weights

**Example - Loading a pre-trained model:**

```python
from braindecode.models import BIOT

# Load pre-trained BIOT model from Hugging Face Hub
model = BIOT.from_pretrained("braindecode/biot-pretrained-prest-16chs")

# Use for your EEG classification task
# ... your code here ...
```

**Example - Pushing your trained model:**

```python
from braindecode.models import EEGNeX

# Train your model
model = EEGNeX(n_chans=22, n_outputs=4, n_times=1000)
# ... training code ...

# Push to the Hub (requires huggingface-cli login)
model.push_to_hub(
    repo_id="username/my-eegnex-model", commit_message="Initial model upload"
)
```

For more details, see the [`EEGModuleMixin`](generated/braindecode.models.EEGModuleMixin.html#braindecode.models.EEGModuleMixin) documentation
and the [Uploading and downloading datasets to Hugging Face Hub](auto_examples/datasets_io/hub_integration.html#hub-integration) tutorial.

* **note:**
  Model configs are generated with Pydantic, a core dependency. With the optional
  `braindecode[typing]` extra (`numpydantic` and `exca`), the channel positions
  in `chs_info` are validated as typed 12-element arrays.

`braindecode.models.base`:

| [`EEGModuleMixin`](generated/braindecode.models.EEGModuleMixin.html#braindecode.models.EEGModuleMixin)([n_outputs, n_chans, ...])   | Mixin class for all EEG models in braindecode.   |
|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|

`braindecode.models`:

<!-- start-model-list -->

| [`ATCNet`](generated/braindecode.models.ATCNet.html#braindecode.models.ATCNet)([n_chans, n_outputs, ...])                                              | ATCNet from Altaheri et al   (2022) [[R2ecdb73d6ab9-1]](generated/braindecode.models.ATCNet.html#r2ecdb73d6ab9-1).                                                                                   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`ATMS`](generated/braindecode.models.ATMS.html#braindecode.models.ATMS)([n_outputs, n_chans, chs_info, ...])                                          | ATM-S EEG/MEG encoder from Li et al. (2024) [[R770574430ada-li2024atm]](generated/braindecode.models.ATMS.html#r770574430ada-li2024atm).                                                             |
| [`AttentionBaseNet`](generated/braindecode.models.AttentionBaseNet.html#braindecode.models.AttentionBaseNet)([n_times, n_chans, ...])                  | AttentionBaseNet from Wimpff M et al (2023) [[R523d6c831d64-Martin2023]](generated/braindecode.models.AttentionBaseNet.html#r523d6c831d64-martin2023).                                               |
| [`AttnSleep`](generated/braindecode.models.AttnSleep.html#braindecode.models.AttnSleep)([sfreq, n_tce, d_model, d_ff, ...])                            | Sleep Staging Architecture from Eldele et al  (2021) [[Re40f69d9f16e-Eldele2021]](generated/braindecode.models.AttnSleep.html#re40f69d9f16e-eldele2021).                                             |
| [`AXON`](generated/braindecode.models.AXON.html#braindecode.models.AXON)([n_outputs, n_chans, chs_info, ...])                                          | AXON, an axis-factorized EEG foundation model from Jain et al. (2026) [[R250ffb096ff8-axon2026]](generated/braindecode.models.AXON.html#r250ffb096ff8-axon2026).                                     |
| [`BaRISTA`](generated/braindecode.models.BaRISTA.html#braindecode.models.BaRISTA)([n_outputs, n_chans, chs_info, ...])                                 | BaRISTA from Oganesian et al (2025) [[Rf66e33847fc0-Oganesian2025]](generated/braindecode.models.BaRISTA.html#rf66e33847fc0-oganesian2025).                                                          |
| [`BBL`](generated/braindecode.models.BBL.html#braindecode.models.BBL)([n_outputs, n_chans, chs_info, n_times, ...])                                    | BBL from Jayalath et al. (2025) [[R418bbebb3dfb-bbl]](generated/braindecode.models.BBL.html#r418bbebb3dfb-bbl).                                                                                      |
| [`BDTCN`](generated/braindecode.models.BDTCN.html#braindecode.models.BDTCN)([n_chans, n_outputs, chs_info, ...])                                       | Braindecode TCN from Gemein, L et al (2020) [[Rd56781dc6fcb-gemein2020]](generated/braindecode.models.BDTCN.html#rd56781dc6fcb-gemein2020).                                                          |
| [`BENDR`](generated/braindecode.models.BENDR.html#braindecode.models.BENDR)([n_chans, n_outputs, n_times, ...])                                        | BENDR (BErt-inspired Neural Data Representations) from Kostas et al (2021) [[R26ccbd70a49a-bendr]](generated/braindecode.models.BENDR.html#r26ccbd70a49a-bendr).                                     |
| [`BIOT`](generated/braindecode.models.BIOT.html#braindecode.models.BIOT)([embed_dim, num_heads, n_layers, ...])                                        | BIOT from Yang et al (2023) [[R606e26b38fe6-Yang2023]](generated/braindecode.models.BIOT.html#r606e26b38fe6-yang2023)                                                                                |
| [`BrainBERT`](generated/braindecode.models.BrainBERT.html#braindecode.models.BrainBERT)([hidden_dim, ffn_dim, n_layers, ...])                          | BrainBERT from Wang et al. (2023) [[Rf54fa634480e-BrainBERT2023]](generated/braindecode.models.BrainBERT.html#rf54fa634480e-brainbert2023).                                                          |
| [`BrainModule`](generated/braindecode.models.BrainModule.html#braindecode.models.BrainModule)([n_chans, n_outputs, n_times, ...])                      | BrainModule from [[Rf869b8ed6368-brainmagick]](generated/braindecode.models.BrainModule.html#rf869b8ed6368-brainmagick), also known as SimpleConv.                                                   |
| [`BrainOF`](generated/braindecode.models.BrainOF.html#braindecode.models.BrainOF)([n_outputs, n_chans, chs_info, ...])                                 | BrainOF from Guo et al (2026) [[R4553092da75f-brainof]](generated/braindecode.models.BrainOF.html#r4553092da75f-brainof).                                                                            |
| [`BrainOmni`](generated/braindecode.models.BrainOmni.html#braindecode.models.BrainOmni)([n_outputs, n_chans, chs_info, ...])                           | BrainOmni from Xiao et al. (2025) [[R9a8f28a4d509-brainomni]](generated/braindecode.models.BrainOmni.html#r9a8f28a4d509-brainomni).                                                                  |
| [`BrainTokenizer`](generated/braindecode.models.BrainTokenizer.html#braindecode.models.BrainTokenizer)([n_outputs, n_chans, ...])                      | BrainTokenizer from Xiao et al. (2025) [[R9031df3dd5f0-brainomni]](generated/braindecode.models.BrainTokenizer.html#r9031df3dd5f0-brainomni).                                                        |
| [`Brant`](generated/braindecode.models.Brant.html#braindecode.models.Brant)([n_outputs, n_chans, chs_info, ...])                                       | Brant from Zhang et al. (2023) [[Rcebd0fff412e-Brant2023]](generated/braindecode.models.Brant.html#rcebd0fff412e-brant2023).                                                                         |
| [`CareSleepNet`](generated/braindecode.models.CareSleepNet.html#braindecode.models.CareSleepNet)([n_outputs, n_chans, chs_info, ...])                  | CareSleepNet from Wang et al. (2024) [[R58c47091c727-caresleepnet2024]](generated/braindecode.models.CareSleepNet.html#r58c47091c727-caresleepnet2024).                                              |
| [`CBraMod`](generated/braindecode.models.CBraMod.html#braindecode.models.CBraMod)([n_outputs, n_chans, chs_info, ...])                                 | **C**riss-**C**ross **Bra**in **Mod**el for EEG Decoding from Wang et al. (2025) [[Rdb05ba1b4969-cbramod]](generated/braindecode.models.CBraMod.html#rdb05ba1b4969-cbramod).                         |
| [`CodeBrain`](generated/braindecode.models.CodeBrain.html#braindecode.models.CodeBrain)([n_outputs, n_chans, chs_info, ...])                           | CodeBrain: Scalable Code EEG Pre-Training for Unified Downstream BCI Tasks.                                                                                                                          |
| [`ContraWR`](generated/braindecode.models.ContraWR.html#braindecode.models.ContraWR)([n_chans, n_outputs, sfreq, ...])                                 | Contrast with the World Representation ContraWR from Yang et al (2023) [[Ra71465cb6797-Yang2021]](generated/braindecode.models.ContraWR.html#ra71465cb6797-yang2021).                                |
| [`CORTEG`](generated/braindecode.models.CORTEG.html#braindecode.models.CORTEG)([n_outputs, n_chans, chs_info, ...])                                    | CORTEG from Yang et al. (2026) [[Rb9affe9793d3-Yang2026b]](generated/braindecode.models.CORTEG.html#rb9affe9793d3-yang2026b).                                                                        |
| [`CSBrain`](generated/braindecode.models.CSBrain.html#braindecode.models.CSBrain)([n_outputs, n_chans, chs_info, ...])                                 | Cross-scale Spatiotemporal Brain Foundation Model from Zhou et al. (2025) [[R4dd11cf2e832-zhou2025csbrain]](generated/braindecode.models.CSBrain.html#r4dd11cf2e832-zhou2025csbrain).                |
| [`CTNet`](generated/braindecode.models.CTNet.html#braindecode.models.CTNet)([n_outputs, n_chans, sfreq, chs_info, ...])                                | CTNet from Zhao, W et al (2024) [[Rc7f1d6cec70c-ctnet]](generated/braindecode.models.CTNet.html#rc7f1d6cec70c-ctnet).                                                                                |
| [`DANCE`](generated/braindecode.models.DANCE.html#braindecode.models.DANCE)([n_outputs, n_chans, chs_info, ...])                                       | DANCE from Lévy et al (2026) [[R583baa0bd918-dance]](generated/braindecode.models.DANCE.html#r583baa0bd918-dance).                                                                                   |
| [`Deep4Net`](generated/braindecode.models.Deep4Net.html#braindecode.models.Deep4Net)([n_chans, n_outputs, n_times, ...])                               | Deep ConvNet model from Schirrmeister et al (2017) [[Rb8ef6c2733ce-Schirrmeister2017]](generated/braindecode.models.Deep4Net.html#rb8ef6c2733ce-schirrmeister2017).                                  |
| [`DeepSleepNet`](generated/braindecode.models.DeepSleepNet.html#braindecode.models.DeepSleepNet)([n_outputs, n_chans, chs_info, ...])                  | DeepSleepNet from Supratak et al (2017) [[R28b528aca953-Supratak2017]](generated/braindecode.models.DeepSleepNet.html#r28b528aca953-supratak2017).                                                   |
| [`DeepSOZ`](generated/braindecode.models.DeepSOZ.html#braindecode.models.DeepSOZ)([n_outputs, n_chans, chs_info, ...])                                 | DeepSOZ from Shama et al. (2023) [[R61d7495ff844-Shama2023]](generated/braindecode.models.DeepSOZ.html#r61d7495ff844-shama2023).                                                                     |
| [`DGCNN`](generated/braindecode.models.DGCNN.html#braindecode.models.DGCNN)([n_outputs, n_chans, chs_info, ...])                                       | DGCNN for EEG classification from Song et al. (2018) [[Rff991d0fb90b-dgcnn]](generated/braindecode.models.DGCNN.html#rff991d0fb90b-dgcnn).                                                           |
| [`DIVER1`](generated/braindecode.models.DIVER1.html#braindecode.models.DIVER1)([n_outputs, n_chans, chs_info, ...])                                    | DIVER-1 from Han et al. (2025) [[Raa6ac0ab42e7-Han2025]](generated/braindecode.models.DIVER1.html#raa6ac0ab42e7-han2025).                                                                            |
| [`DuIN`](generated/braindecode.models.DuIN.html#braindecode.models.DuIN)([n_outputs, n_chans, chs_info, ...])                                          | Du-IN from Zheng et al. (2024) [[R23b5281b4d86-DuIN2024]](generated/braindecode.models.DuIN.html#r23b5281b4d86-duin2024).                                                                            |
| [`EEGCLIP`](generated/braindecode.models.EEGCLIP.html#braindecode.models.EEGCLIP)([n_outputs, n_chans, n_times, ...])                                  | Dual encoder for contrastive alignment of EEG and text [[R071b2450b709-eegclip]](generated/braindecode.models.EEGCLIP.html#r071b2450b709-eegclip).                                                   |
| [`EEGConformer`](generated/braindecode.models.EEGConformer.html#braindecode.models.EEGConformer)([n_outputs, n_chans, ...])                            | EEG Conformer from Song et al (2022) [[Rd6c0fefc356a-song2022]](generated/braindecode.models.EEGConformer.html#rd6c0fefc356a-song2022).                                                              |
| [`EEGDINO`](generated/braindecode.models.EEGDINO.html#braindecode.models.EEGDINO)([n_outputs, n_chans, chs_info, ...])                                 | EEG-DINO from Wang et al. (2025) [[R8a8c4f990233-eegdino]](generated/braindecode.models.EEGDINO.html#r8a8c4f990233-eegdino).                                                                         |
| [`EEGInceptionERP`](generated/braindecode.models.EEGInceptionERP.html#braindecode.models.EEGInceptionERP)([n_chans, n_outputs, ...])                   | EEG Inception for ERP-based from Santamaria-Vazquez et al (2020) [[R37c4761d4e92-santamaria2020]](generated/braindecode.models.EEGInceptionERP.html#r37c4761d4e92-santamaria2020).                   |
| [`EEGInceptionMI`](generated/braindecode.models.EEGInceptionMI.html#braindecode.models.EEGInceptionMI)([n_chans, n_outputs, ...])                      | EEG Inception for Motor Imagery, as proposed in Zhang et al. (2021) [[Rc36ed781f4f5-1]](generated/braindecode.models.EEGInceptionMI.html#rc36ed781f4f5-1).                                           |
| [`EEGITNet`](generated/braindecode.models.EEGITNet.html#braindecode.models.EEGITNet)([n_outputs, n_chans, n_times, ...])                               | EEG-ITNet from Salami, et al (2022) [[R7fe571f46200-Salami2022]](generated/braindecode.models.EEGITNet.html#r7fe571f46200-salami2022)                                                                |
| [`EEGMiner`](generated/braindecode.models.EEGMiner.html#braindecode.models.EEGMiner)([method, n_chans, n_outputs, ...])                                | EEGMiner from Ludwig et al (2024) [[R66a8789ab6ed-eegminer]](generated/braindecode.models.EEGMiner.html#r66a8789ab6ed-eegminer).                                                                     |
| [`EEGNet`](generated/braindecode.models.EEGNet.html#braindecode.models.EEGNet)([n_chans, n_outputs, n_times, ...])                                     | EEGNet model from Lawhern et al (2018) [[Rffa56cc934a8-Lawhern2018]](generated/braindecode.models.EEGNet.html#rffa56cc934a8-lawhern2018).                                                            |
| [`EEGNeX`](generated/braindecode.models.EEGNeX.html#braindecode.models.EEGNeX)([n_chans, n_outputs, n_times, ...])                                     | EEGNeX model from Chen et al (2024) [[R60f8df15fd80-eegnex]](generated/braindecode.models.EEGNeX.html#r60f8df15fd80-eegnex).                                                                         |
| [`EEGPT`](generated/braindecode.models.EEGPT.html#braindecode.models.EEGPT)([n_outputs, n_chans, chs_info, ...])                                       | EEGPT: Pretrained Transformer for Universal and Reliable Representation of EEG Signals from Wang et al. (2024) [[R025fd21f633e-eegpt]](generated/braindecode.models.EEGPT.html#r025fd21f633e-eegpt). |
| [`EEGSimpleConv`](generated/braindecode.models.EEGSimpleConv.html#braindecode.models.EEGSimpleConv)([n_outputs, n_chans, sfreq, ...])                  | EEGSimpleConv from Ouahidi, YE et al (2023) [[R5661533ddc63-Yassine2023]](generated/braindecode.models.EEGSimpleConv.html#r5661533ddc63-yassine2023).                                                |
| [`EEGSym`](generated/braindecode.models.EEGSym.html#braindecode.models.EEGSym)([n_chans, n_outputs, n_times, ...])                                     | EEGSym from Pérez-Velasco et al (2022) [[R871bea9be1d1-eegsym2022]](generated/braindecode.models.EEGSym.html#r871bea9be1d1-eegsym2022).                                                              |
| [`EEGTCNet`](generated/braindecode.models.EEGTCNet.html#braindecode.models.EEGTCNet)([n_chans, n_outputs, n_times, ...])                               | EEGTCNet model from Ingolfsson et al (2020) [[Rc25b3d8a3a40-ingolfsson2020]](generated/braindecode.models.EEGTCNet.html#rc25b3d8a3a40-ingolfsson2020).                                               |
| [`EEGX`](generated/braindecode.models.EEGX.html#braindecode.models.EEGX)([n_outputs, n_chans, chs_info, ...])                                          | EEG-X from Mohammadi Foumani et al. (2025/2026) [[R1f652807747f-eegx]](generated/braindecode.models.EEGX.html#r1f652807747f-eegx).                                                                   |
| [`EMG2QwertyNet`](generated/braindecode.models.EMG2QwertyNet.html#braindecode.models.EMG2QwertyNet)([n_outputs, n_chans, sfreq, ...])                  | Decoder mapping surface electromyography (sEMG) to keystrokes (emg2qwerty) [[R6311dcb4571d-emg2qwerty2024]](generated/braindecode.models.EMG2QwertyNet.html#r6311dcb4571d-emg2qwerty2024).           |
| [`EpiNT`](generated/braindecode.models.EpiNT.html#braindecode.models.EpiNT)([patch_size, embed_dim, n_layers, ...])                                    | EpiNT from Zhang et al. (2025) [[Rf7b0d36f5d53-EpiNT2025]](generated/braindecode.models.EpiNT.html#rf7b0d36f5d53-epint2025).                                                                         |
| [`FBCNet`](generated/braindecode.models.FBCNet.html#braindecode.models.FBCNet)([n_chans, n_outputs, chs_info, ...])                                    | FBCNet from Mane, R et al (2021) [[R9769c9f8e3f7-fbcnet2021]](generated/braindecode.models.FBCNet.html#r9769c9f8e3f7-fbcnet2021).                                                                    |
| [`FBLightConvNet`](generated/braindecode.models.FBLightConvNet.html#braindecode.models.FBLightConvNet)([n_chans, n_outputs, ...])                      | LightConvNet from Ma, X et al (2023) [[R501137d6e8c9-lightconvnet]](generated/braindecode.models.FBLightConvNet.html#r501137d6e8c9-lightconvnet).                                                    |
| [`FBMSNet`](generated/braindecode.models.FBMSNet.html#braindecode.models.FBMSNet)([n_chans, n_outputs, chs_info, ...])                                 | FBMSNet from Liu et al (2022) [[Re7850041dabd-fbmsnet]](generated/braindecode.models.FBMSNet.html#re7850041dabd-fbmsnet).                                                                            |
| [`FNIRS4D`](generated/braindecode.models.FNIRS4D.html#braindecode.models.FNIRS4D)([n_outputs, n_chans, chs_info, ...])                                 | fNIRS4D from Wang et al. (2026).                                                                                                                                                                     |
| [`FNIRSCNN1D`](generated/braindecode.models.FNIRSCNN1D.html#braindecode.models.FNIRSCNN1D)([n_outputs, n_chans, chs_info, ...])                        | FNIRSCNN1D, the 1D-CNN of Trakoolwilaiwan et al. (2018), as in GeoNIRS.                                                                                                                              |
| [`FNIRSNet`](generated/braindecode.models.FNIRSNet.html#braindecode.models.FNIRSNet)([n_outputs, n_chans, chs_info, ...])                              | fNIRSNet from Wang et al. (2023).                                                                                                                                                                    |
| [`FNIRSPreT`](generated/braindecode.models.FNIRSPreT.html#braindecode.models.FNIRSPreT)([n_outputs, n_chans, chs_info, ...])                           | fNIRS-PreT from Wang et al. (2022).                                                                                                                                                                  |
| [`FNIRST`](generated/braindecode.models.FNIRST.html#braindecode.models.FNIRST)([n_outputs, n_chans, chs_info, ...])                                    | fNIRS-T from Wang et al. (2022).                                                                                                                                                                     |
| [`GCNsNet`](generated/braindecode.models.GCNsNet.html#braindecode.models.GCNsNet)([n_outputs, n_chans, chs_info, ...])                                 | GCNs-Net from Hou et al. (2022) [[Rfeeb4d7446ec-hou2022gcns]](generated/braindecode.models.GCNsNet.html#rfeeb4d7446ec-hou2022gcns).                                                                  |
| [`GeoNIRS`](generated/braindecode.models.GeoNIRS.html#braindecode.models.GeoNIRS)([n_outputs, n_chans, chs_info, ...])                                 | GeoNIRS from Li et al. (2026).                                                                                                                                                                       |
| [`Guetschel2026`](generated/braindecode.models.Guetschel2026.html#braindecode.models.Guetschel2026)([n_outputs, n_chans, ...])                         | Encoder of the EEG masking-geometry study from Guetschel et al. (2026) [[R308a17ba52fb-guetschel2026]](generated/braindecode.models.Guetschel2026.html#r308a17ba52fb-guetschel2026).                 |
| [`IFNet`](generated/braindecode.models.IFNet.html#braindecode.models.IFNet)([n_chans, n_outputs, n_times, ...])                                        | IFNetV2 from Wang J et al (2023) [[Rd9f3b242e751-ifnet]](generated/braindecode.models.IFNet.html#rd9f3b242e751-ifnet).                                                                               |
| [`JungMAE`](generated/braindecode.models.JungMAE.html#braindecode.models.JungMAE)([n_outputs, n_chans, chs_info, ...])                                 | JungMAE from Jung et al. (2025), as implemented by the GeoNIRS authors.                                                                                                                              |
| [`Labram`](generated/braindecode.models.Labram.html#braindecode.models.Labram)([n_times, n_outputs, chs_info, ...])                                    | Labram from Jiang, W B et al (2024) [[Rb5cdfc6ea4fe-Jiang2024]](generated/braindecode.models.Labram.html#rb5cdfc6ea4fe-jiang2024).                                                                   |
| [`LISA`](generated/braindecode.models.LISA.html#braindecode.models.LISA)([n_outputs, n_chans, chs_info, ...])                                          | LISA (Linear, Interpretable, Slim and Aware) from Semenkov et al. (2026).                                                                                                                            |
| [`LUNA`](generated/braindecode.models.LUNA.html#braindecode.models.LUNA)([n_outputs, n_chans, n_times, sfreq, ...])                                    | LUNA from Döner et al [[Ra888573a1c66-LUNA]](generated/braindecode.models.LUNA.html#ra888573a1c66-luna).                                                                                             |
| [`MAPA`](generated/braindecode.models.MAPA.html#braindecode.models.MAPA)([n_outputs, n_chans, chs_info, ...])                                          | MAPA from Tang, Spalding and Cogan (2026) [[Rdfa8ba30d9a1-Tang2026]](generated/braindecode.models.MAPA.html#rdfa8ba30d9a1-tang2026).                                                                 |
| [`MEDFormer`](generated/braindecode.models.MEDFormer.html#braindecode.models.MEDFormer)([n_chans, n_outputs, n_times, ...])                            | Medformer from Wang et al (2024) [[Rf62d33a1206f-Medformer2024]](generated/braindecode.models.MEDFormer.html#rf62d33a1206f-medformer2024).                                                           |
| [`MEGGPT`](generated/braindecode.models.MEGGPT.html#braindecode.models.MEGGPT)([n_outputs, n_chans, chs_info, ...])                                    | MEG-GPT from Huang et al. (2026) [huang2026meggpt].                                                                                                                                                  |
| [`MEGXL`](generated/braindecode.models.MEGXL.html#braindecode.models.MEGXL)([n_outputs, n_chans, chs_info, ...])                                       | MEG-XL from Jayalath and Parker Jones (2026) [[Rd5be6a820052-megxl]](generated/braindecode.models.MEGXL.html#rd5be6a820052-megxl).                                                                   |
| [`MetaNeuromotorHand`](generated/braindecode.models.MetaNeuromotorHand.html#braindecode.models.MetaNeuromotorHand)([n_outputs, n_chans, ...])          | Generic neuromotor interface for handwriting from Meta (2025) [[R56528df87fac-gni2025]](generated/braindecode.models.MetaNeuromotorHand.html#r56528df87fac-gni2025).                                 |
| [`MIRepNet`](generated/braindecode.models.MIRepNet.html#braindecode.models.MIRepNet)([n_outputs, n_chans, chs_info, ...])                              | MIRepNet from Liu et al. (2026) [[R262b054dda18-liu2026mirepnet]](generated/braindecode.models.MIRepNet.html#r262b054dda18-liu2026mirepnet).                                                         |
| [`MSCFormer`](generated/braindecode.models.MSCFormer.html#braindecode.models.MSCFormer)([n_outputs, n_chans, sfreq, ...])                              | MSCFormer from Zhao, W et al (2025) [[R145bcee8b1ba-mscformer]](generated/braindecode.models.MSCFormer.html#r145bcee8b1ba-mscformer).                                                                |
| [`MSVTNet`](generated/braindecode.models.MSVTNet.html#braindecode.models.MSVTNet)([n_chans, n_outputs, n_times, ...])                                  | MSVTNet model from Liu K et al (2024) from [[R0733e66fed6d-msvt2024]](generated/braindecode.models.MSVTNet.html#r0733e66fed6d-msvt2024).                                                             |
| [`MtReNIRS`](generated/braindecode.models.MtReNIRS.html#braindecode.models.MtReNIRS)([n_outputs, n_chans, chs_info, ...])                              | MtReNIRS from Chae et al. (2026).                                                                                                                                                                    |
| [`MVPFormer`](generated/braindecode.models.MVPFormer.html#braindecode.models.MVPFormer)([n_outputs, n_chans, chs_info, ...])                           | MVPFormer from Carzaniga et al. (2026) [[Rb9b969c351d7-Carzaniga2026]](generated/braindecode.models.MVPFormer.html#rb9b969c351d7-carzaniga2026).                                                     |
| [`NeuroPose`](generated/braindecode.models.NeuroPose.html#braindecode.models.NeuroPose)([n_outputs, n_chans, chs_info, ...])                           | NeuroPose from Liu et al (2021) [[R50cdf843b812-liu2021neuropose]](generated/braindecode.models.NeuroPose.html#r50cdf843b812-liu2021neuropose).                                                      |
| [`NeuroRVQ`](generated/braindecode.models.NeuroRVQ.html#braindecode.models.NeuroRVQ)([n_outputs, n_chans, chs_info, ...])                              | NeuroRVQ foundation model for EEG, ECG and EMG from Barmpas et al. [[R66b4b6688126-neurorvq]](generated/braindecode.models.NeuroRVQ.html#r66b4b6688126-neurorvq).                                    |
| [`NeuroRVQTokenizer`](generated/braindecode.models.NeuroRVQTokenizer.html#braindecode.models.NeuroRVQTokenizer)([n_outputs, n_chans, ...])             | NeuroRVQ multi-scale residual-vector-quantized biosignal tokenizer from Barmpas et al. [[R8de28e16bd52-neurorvq]](generated/braindecode.models.NeuroRVQTokenizer.html#r8de28e16bd52-neurorvq).       |
| [`NICE`](generated/braindecode.models.NICE.html#braindecode.models.NICE)([n_outputs, n_chans, chs_info, ...])                                          | NICE EEG/MEG encoder from Song et al. (2024) [[R1d76e922b047-song2024nice]](generated/braindecode.models.NICE.html#r1d76e922b047-song2024nice).                                                      |
| [`PBT`](generated/braindecode.models.PBT.html#braindecode.models.PBT)([n_chans, n_outputs, n_times, chs_info, ...])                                    | Patched Brain Transformer (PBT) model from Klein et al (2025) [[Re7f840f86627-pbt]](generated/braindecode.models.PBT.html#re7f840f86627-pbt).                                                        |
| [`PopulationTransformer`](generated/braindecode.models.PopulationTransformer.html#braindecode.models.PopulationTransformer)([n_outputs, n_chans, ...]) | PopulationTransformer (PopT) from Chau et al. (2024) [[R1b4476d13843-PopT2024]](generated/braindecode.models.PopulationTransformer.html#r1b4476d13843-popt2024).                                     |
| [`Pratibha2`](generated/braindecode.models.Pratibha2.html#braindecode.models.Pratibha2)([n_outputs, n_chans, chs_info, ...])                           | PRATIBHA-2 (formerly MANAS-2) from Kulkarni et al. (2026) [[R7423b06bb76f-manas2]](generated/braindecode.models.Pratibha2.html#r7423b06bb76f-manas2).                                                |
| [`ResBiLSTM`](generated/braindecode.models.ResBiLSTM.html#braindecode.models.ResBiLSTM)([n_outputs, n_chans, chs_info, ...])                           | ResBiLSTM from Zhao et al. (2024) [[R38f6a0a6305b-resbilstm]](generated/braindecode.models.ResBiLSTM.html#r38f6a0a6305b-resbilstm).                                                                  |
| [`REVE`](generated/braindecode.models.REVE.html#braindecode.models.REVE)([n_outputs, n_chans, chs_info, ...])                                          | **R**epresentation for **E**EG with **V**ersatile **E**mbeddings (REVE) from El Ouahidi et al. (2025) [[Rfc92bf36d5c3-reve]](generated/braindecode.models.REVE.html#rfc92bf36d5c3-reve).             |
| [`SAMBA`](generated/braindecode.models.SAMBA.html#braindecode.models.SAMBA)([n_outputs, n_chans, chs_info, ...])                                       | SAMBA from Hong et al. (2026) [[R1877a36ba1d3-samba]](generated/braindecode.models.SAMBA.html#r1877a36ba1d3-samba).                                                                                  |
| [`SCCNet`](generated/braindecode.models.SCCNet.html#braindecode.models.SCCNet)([n_chans, n_outputs, n_times, ...])                                     | SCCNet from Wei, C S (2019) [[Rbd95e5cdbbde-sccnet]](generated/braindecode.models.SCCNet.html#rbd95e5cdbbde-sccnet).                                                                                 |
| [`SeizureTransformer`](generated/braindecode.models.SeizureTransformer.html#braindecode.models.SeizureTransformer)([n_outputs, n_chans, ...])          | SeizureTransformer from Wu et al. (2025) [[Re066a283f37e-Wu2025]](generated/braindecode.models.SeizureTransformer.html#re066a283f37e-wu2025).                                                        |
| [`SensingDynamics`](generated/braindecode.models.SensingDynamics.html#braindecode.models.SensingDynamics)([n_outputs, n_chans, ...])                   | SensingDynamics from Sîmpetru et al. (2022) [[R6a078fb61066-simpetru2022]](generated/braindecode.models.SensingDynamics.html#r6a078fb61066-simpetru2022).                                            |
| [`ShallowFBCSPNet`](generated/braindecode.models.ShallowFBCSPNet.html#braindecode.models.ShallowFBCSPNet)([n_chans, n_outputs, ...])                   | Shallow ConvNet model from Schirrmeister et al (2017) [[R9432a19f6121-Schirrmeister2017]](generated/braindecode.models.ShallowFBCSPNet.html#r9432a19f6121-schirrmeister2017).                        |
| [`SignalJEPA`](generated/braindecode.models.SignalJEPA.html#braindecode.models.SignalJEPA)([n_outputs, n_chans, chs_info, ...])                        | Architecture introduced in signal-JEPA for self-supervised pre-training, Guetschel, P et al (2024) [[R62b31c4b9b52-1]](generated/braindecode.models.SignalJEPA.html#r62b31c4b9b52-1)                 |
| [`SignalJEPA_Contextual`](generated/braindecode.models.SignalJEPA_Contextual.html#braindecode.models.SignalJEPA_Contextual)([n_outputs, n_chans, ...]) | Contextual downstream architecture introduced in signal-JEPA Guetschel, P et al (2024) [[Rb25bb9e753a8-1]](generated/braindecode.models.SignalJEPA_Contextual.html#rb25bb9e753a8-1).                 |
| [`SignalJEPA_PostLocal`](generated/braindecode.models.SignalJEPA_PostLocal.html#braindecode.models.SignalJEPA_PostLocal)([n_outputs, n_chans, ...])    | Post-local downstream architecture introduced in signal-JEPA Guetschel, P et al (2024) [[R29e8e87440e5-1]](generated/braindecode.models.SignalJEPA_PostLocal.html#r29e8e87440e5-1).                  |
| [`SignalJEPA_PreLocal`](generated/braindecode.models.SignalJEPA_PreLocal.html#braindecode.models.SignalJEPA_PreLocal)([n_outputs, n_chans, ...])       | Pre-local downstream architecture introduced in signal-JEPA Guetschel, P et al (2024) [[R795e75e58da6-1]](generated/braindecode.models.SignalJEPA_PreLocal.html#r795e75e58da6-1).                    |
| [`SincShallowNet`](generated/braindecode.models.SincShallowNet.html#braindecode.models.SincShallowNet)([num_time_filters, ...])                        | Sinc-ShallowNet from Borra, D et al (2020) [[R4fd1ba6a7153-borra2020]](generated/braindecode.models.SincShallowNet.html#r4fd1ba6a7153-borra2020).                                                    |
| [`SleepFM`](generated/braindecode.models.SleepFM.html#braindecode.models.SleepFM)([n_outputs, n_chans, chs_info, ...])                                 | Sleep foundation model for multimodal polysomnography [[Ra3952947b700-sleepfm2026]](generated/braindecode.models.SleepFM.html#ra3952947b700-sleepfm2026).                                            |
| [`SleepFMStager`](generated/braindecode.models.SleepFMStager.html#braindecode.models.SleepFMStager)([n_outputs, n_chans, ...])                         | SleepFM encoder with the released patch-wise sleep-staging head [[R121a10d69779-sleepfm2026]](generated/braindecode.models.SleepFMStager.html#r121a10d69779-sleepfm2026).                            |
| [`SleepStagerBlanco2020`](generated/braindecode.models.SleepStagerBlanco2020.html#braindecode.models.SleepStagerBlanco2020)([n_chans, sfreq, ...])     | Sleep staging architecture from Blanco et al (2020) from [[Rb3eee9d9e81a-Blanco2020]](generated/braindecode.models.SleepStagerBlanco2020.html#rb3eee9d9e81a-blanco2020)                              |
| [`SleepStagerChambon2018`](generated/braindecode.models.SleepStagerChambon2018.html#braindecode.models.SleepStagerChambon2018)([n_chans, sfreq, ...])  | Sleep staging architecture from Chambon et al. (2018) [[R89163c5eab6a-Chambon2018]](generated/braindecode.models.SleepStagerChambon2018.html#r89163c5eab6a-chambon2018).                             |
| [`SPARCNet`](generated/braindecode.models.SPARCNet.html#braindecode.models.SPARCNet)([n_chans, n_times, n_outputs, ...])                               | Seizures, Periodic and Rhythmic pattern Continuum Neural Network (SPaRCNet) from Jing et al (2023) [[Rf8eed20f8ca2-jing2023]](generated/braindecode.models.SPARCNet.html#rf8eed20f8ca2-jing2023).    |
| [`SSTDPN`](generated/braindecode.models.SSTDPN.html#braindecode.models.SSTDPN)([n_chans, n_times, n_outputs, ...])                                     | SSTDPN from Can Han et al (2025) [[R15c5a176a51e-Han2025]](generated/braindecode.models.SSTDPN.html#r15c5a176a51e-han2025).                                                                          |
| [`STEEGFormer`](generated/braindecode.models.STEEGFormer.html#braindecode.models.STEEGFormer)([n_outputs, n_chans, chs_info, ...])                     | STEEGFormer from Yang et al. (2026) [[R2168339d6ac8-Yang2026]](generated/braindecode.models.STEEGFormer.html#r2168339d6ac8-yang2026).                                                                |
| [`SyncNet`](generated/braindecode.models.SyncNet.html#braindecode.models.SyncNet)([n_chans, n_times, n_outputs, ...])                                  | Synchronization Network (SyncNet) from Li, Y et al (2017) [[R5cdbe961b734-Li2017]](generated/braindecode.models.SyncNet.html#r5cdbe961b734-li2017).                                                  |
| [`TCCNet`](generated/braindecode.models.TCCNet.html#braindecode.models.TCCNet)([n_outputs, n_chans, chs_info, ...])                                    | TCCNet from Tsinganos et al. (2019) [[Rb55eacc785fb-tccnet2019]](generated/braindecode.models.TCCNet.html#rb55eacc785fb-tccnet2019).                                                                 |
| [`TCFormer`](generated/braindecode.models.TCFormer.html#braindecode.models.TCFormer)([n_outputs, n_chans, chs_info, ...])                              | TCFormer from Altaheri et al (2025) [[Rd79f90b7998b-tcformer]](generated/braindecode.models.TCFormer.html#rd79f90b7998b-tcformer).                                                                   |
| [`TFMTokenizer`](generated/braindecode.models.TFMTokenizer.html#braindecode.models.TFMTokenizer)([n_outputs, n_chans, chs_info, ...])                  | Time-Frequency Motif (TFM) tokenizer from Pradeepkumar et al. (2026) [[R0a6852c58b1e-tfm2026]](generated/braindecode.models.TFMTokenizer.html#r0a6852c58b1e-tfm2026).                                |
| [`TFMTokenizerOutput`](generated/braindecode.models.TFMTokenizerOutput.html#braindecode.models.TFMTokenizerOutput)(reconstruction, ...)                | Outputs of [`TFMTokenizer.tokenize()`](generated/braindecode.models.TFMTokenizer.html#braindecode.models.TFMTokenizer.tokenize).                                                                     |
| [`TIDNet`](generated/braindecode.models.TIDNet.html#braindecode.models.TIDNet)([n_chans, n_outputs, n_times, ...])                                     | Thinker Invariance DenseNet model from Kostas et al (2020) [[Re74dd80418c9-TIDNet]](generated/braindecode.models.TIDNet.html#re74dd80418c9-tidnet).                                                  |
| [`TinyMyo`](generated/braindecode.models.TinyMyo.html#braindecode.models.TinyMyo)([n_outputs, n_chans, chs_info, ...])                                 | TinyMyo from Fasulo et al. (2026).                                                                                                                                                                   |
| [`TMSANet`](generated/braindecode.models.TMSANet.html#braindecode.models.TMSANet)([n_outputs, n_chans, n_times, ...])                                  | TMSA-Net from Zhao and Zhu (2025) [[Ra1d0355d04de-tmsanet]](generated/braindecode.models.TMSANet.html#ra1d0355d04de-tmsanet).                                                                        |
| [`TSception`](generated/braindecode.models.TSception.html#braindecode.models.TSception)([n_chans, n_outputs, ...])                                     | TSception model from Ding et al. (2020) from [[R576865d14b94-ding2020]](generated/braindecode.models.TSception.html#r576865d14b94-ding2020).                                                         |
| [`UniversalBrainModel`](generated/braindecode.models.UniversalBrainModel.html#braindecode.models.UniversalBrainModel)([n_outputs, n_chans, ...])       | Universal Brain Model from Banville et al (2026) [[Rc998737c31ab-banville2026]](generated/braindecode.models.UniversalBrainModel.html#rc998737c31ab-banville2026).                                   |
| [`USleep`](generated/braindecode.models.USleep.html#braindecode.models.USleep)([n_chans, sfreq, depth, ...])                                           | Sleep staging architecture from Perslev et al (2021) [[R58a5e8182f0a-1]](generated/braindecode.models.USleep.html#r58a5e8182f0a-1).                                                                  |
| [`VEMG2Pose`](generated/braindecode.models.VEMG2Pose.html#braindecode.models.VEMG2Pose)([n_outputs, n_chans, chs_info, ...])                           | VEMG2Pose from Salter et al (2024) [[R7d445cdb04f7-salter2024]](generated/braindecode.models.VEMG2Pose.html#r7d445cdb04f7-salter2024).                                                               |
| [`ZUNA`](generated/braindecode.models.ZUNA.html#braindecode.models.ZUNA)([n_outputs, n_chans, chs_info, ...])                                          | ZUNA from Warner et al. (2026) [[Rc751ab0dc940-Warner2026ZUNA]](generated/braindecode.models.ZUNA.html#rc751ab0dc940-warner2026zuna).                                                                |
<!-- end-model-list -->

<a id="onnx-export"></a>

<a id="export-a-model-to-onnx"></a>

### Export a model to ONNX

Use PyTorch 2.11 or later for the full catalog. Install the exporter with `pip install
onnx onnxscript` and add `onnxruntime` to run the saved graph. Load your trained
checkpoint before calling [`export_onnx()`](generated/braindecode.models.export_onnx.html#braindecode.models.export_onnx) to include its weights.

```python
from braindecode.models import EEGNet, export_onnx

model = EEGNet(n_chans=3, n_times=1000, n_outputs=2)
export_onnx(model, "eegnet.onnx")
```

Shapes are fixed by default. After `adapt_input`, pass a representative
`example_input`. Initialize codebooks and fit GCNsNet’s graph and classifier before
export. For flat or collinear signals, construct `MetaNeuromotorHand` with
`portable_matrix_log=True` before loading weights. This can change predictions.
Compare the graph with PyTorch on your own signals.

| [`export_onnx`](generated/braindecode.models.export_onnx.html#braindecode.models.export_onnx)(model, path[, example_input])   | Save an evaluation graph with PyTorch's Dynamo exporter (opset 18).   |
|-------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|

<a id="diver-1-recording-metadata"></a>

### DIVER-1 recording metadata

### braindecode.models.diver1.channel_metadata_from_chs_info(chs_info)

Build DIVER-1 coordinate and electrode-type metadata from MNE channel info.

* **Parameters:**
  **chs_info** ([`list`](https://docs.python.org/3/builtins/stdtypes.html#list)[[`dict`](https://docs.python.org/3/builtins/stdtypes.html#dict)]) – One MNE `info["chs"]` entry per channel, with `kind` and `loc`.
* **Returns:**
  Float32 `(n_chans, 5)` tensor: xyz in millimetres, modality
  (EEG=0, intracranial=1), and subtype (grid=0, strip=1, depth=2,
  unknown=-1). MNE cannot identify strips. Missing coordinates are NaN.
  These slots follow DIVER-1’s vocabulary, not MNE kind codes.
* **Return type:**
  [`Tensor`](https://docs.pytorch.org/docs/stable/tensors.html#torch.Tensor)

### Examples

```pycon
>>> import mne
>>> info = mne.create_info(["A1", "A2"], 500.0, "seeg")
>>> channel_metadata_from_chs_info(info["chs"])[:, 3:].tolist()
[[1.0, 2.0], [1.0, 2.0]]
```

<!-- !! processed by numpydoc !! -->

<a id="reve-masking"></a>

### REVE masking

### braindecode.models.reve.reve_block_masks(pos, , n_patches, mask_ratio=0.55, radius=0.03, block_patches=3, dropout_ratio=0.1, dropout_radius=0.04, rng=None)

Draw REVE’s spatio-temporal block masks of one window.

#### Versionadded
Added in version 2.2.

A port of `create_block_masks` and `spatial_masking` of reve_eeg
([https://github.com/elouayas/reve_eeg](https://github.com/elouayas/reve_eeg), `src/utils/data_loading.py`, MIT),
the defaults from its `src/configs/preprocessing/default.yaml`.

A draw hides the channels within `radius` of random visible channels until
at least `int(mask_ratio * n_chans)` are hidden, then keeps that many. One
draw hides `block_patches` consecutive patches, and each of the
`n_patches % block_patches` trailing patches gets a draw of its own. A
first draw, with `dropout_ratio` and `dropout_radius`, picks
`int(dropout_ratio * n_chans)` channels hidden in every patch (channel dropout); every later draw keeps
them and fills the quota with its other channels in random order. Each
patch hides exactly `int(mask_ratio * n_chans)` channels: 110 of 209
tokens for 19 channels and 11 patches, 770 of 1,419 for 129.

Differences from reve_eeg 06a7059: the tokens are numbered channel-major, as
[`REVE`](generated/braindecode.models.REVE.html#braindecode.models.REVE) lays them out (the reference numbered them
patch-major); the quota is cut at random with the dropout channels kept in
every patch (the reference kept the lowest channel indices of each draw and
drew the trailing patches without the dropout channels); windows with
`n_patches % block_patches == 0` or `n_patches < block_patches` are
masked (the reference raises); the indices are sorted (the reference
shuffles them).

* **Parameters:**
  * **pos** ([`ndarray`](https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html#numpy.ndarray) | [`Tensor`](https://docs.pytorch.org/docs/stable/tensors.html#torch.Tensor)) – Electrode positions `(n_chans, 3)` in meters.
  * **n_patches** ([`int`](https://docs.python.org/3/builtins/functions.html#int)) – Patches per channel, as [`REVE`](generated/braindecode.models.REVE.html#braindecode.models.REVE) cuts the window.
  * **mask_ratio** ([`float`](https://docs.python.org/3/builtins/functions.html#float)) – Fraction of the channels hidden in each patch (reference
    `masking.ratio`).
  * **radius** ([`float`](https://docs.python.org/3/builtins/functions.html#float)) – Radius in meters of a hidden neighborhood (`radius_spat_mask`).
  * **block_patches** ([`int`](https://docs.python.org/3/builtins/functions.html#int)) – Consecutive patches one draw hides (`radius_temp_mask`).
  * **dropout_ratio** ([`float`](https://docs.python.org/3/builtins/functions.html#float)) – Fraction of the channels hidden in every patch, at most `mask_ratio`;
    0 drops none.
  * **dropout_radius** ([`float`](https://docs.python.org/3/builtins/functions.html#float)) – Radius in meters of the dropout neighborhoods (`dropout_radius`).
  * **rng** ([`Generator`](https://numpy.org/doc/stable/reference/random/generator.html#numpy.random.Generator) | [`RandomState`](https://numpy.org/doc/stable/reference/random/legacy.html#numpy.random.RandomState) | [`None`](https://docs.python.org/3/builtins/constants.html#None)) – Source of the draws; `numpy.random.default_rng()` if `None`.
* **Return type:**
  [`tuple`](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[`Tensor`](https://docs.pytorch.org/docs/stable/tensors.html#torch.Tensor), [`Tensor`](https://docs.pytorch.org/docs/stable/tensors.html#torch.Tensor)]
* **Returns:**
  * **masked** (*torch.Tensor*) – Sorted `int64` indices of the hidden tokens; channel `c`, patch `t`
    is token `c * n_patches + t`.
  * **unmasked** (*torch.Tensor*) – Sorted `int64` indices of the visible tokens, the rest.

<!-- !! processed by numpydoc !! -->

<a id="model-utilities"></a>

### Model utilities

| [`build_model_config`](generated/braindecode.models.build_model_config.html#braindecode.models.build_model_config)(model)                                                                   | Build a JSON-serializable config dict from a model instance.     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [`extract_channel_locations_from_chs_info`](generated/braindecode.models.extract_channel_locations_from_chs_info.html#braindecode.models.extract_channel_locations_from_chs_info)(chs_info) | Extract 3D channel locations from MNE-style channel information. |
| [`positions_from_chs_info`](generated/braindecode.models.positions_from_chs_info.html#braindecode.models.positions_from_chs_info)(chs_info)                                                 | `(n_chans, 2)` electrode xy normalized to `[0, 1]` per axis.     |

<a id="modules"></a>

## Modules

`braindecode.modules`:

This module contains the building blocks for Braindecode models. It contains activation
functions, convolutional layers, attention mechanisms, filter banks, and other
utilities.

<a id="activation"></a>

### Activation

These modules wrap specialized activation functions—e.g., safe logarithms for numerical
stability.

`braindecode.modules.activation`:

| [`GatedLinearUnit`](generated/activation/braindecode.modules.GatedLinearUnit.html#braindecode.modules.GatedLinearUnit)([activation])      | Generalized gated linear unit (GLU family).   |
|-------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| [`LogActivation`](generated/activation/braindecode.modules.LogActivation.html#braindecode.modules.LogActivation)([epsilon])               | Logarithm activation function.                |
| [`SafeLog`](generated/activation/braindecode.modules.SafeLog.html#braindecode.modules.SafeLog)([epsilon])                                 | Safe logarithm activation function module.    |
| [`SmoothMaximumUnit`](generated/activation/braindecode.modules.SmoothMaximumUnit.html#braindecode.modules.SmoothMaximumUnit)([alpha, mu]) | Learnable smooth maximum activation.          |
| [`Square`](generated/activation/braindecode.modules.Square.html#braindecode.modules.Square)(\*args, \*\*kwargs)                           | Element-wise square activation.               |

<a id="attention"></a>

### Attention

These modules implement various attention mechanisms, including multi’head attention and
squeeze and excitation layers.

`braindecode.modules.attention`:

| [`CAT`](generated/attention/braindecode.modules.CAT.html#braindecode.modules.CAT)(in_channels, reduction_rate, kernel_size)                                                                 | Attention Mechanism from [[R4b3f3c7c2fe2-Wu2023]](generated/attention/braindecode.modules.CAT.html#r4b3f3c7c2fe2-wu2023).                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`CBAM`](generated/attention/braindecode.modules.CBAM.html#braindecode.modules.CBAM)(in_channels, reduction_rate, kernel_size)                                                              | Convolutional Block Attention Module from [[R8389a3af090c-Woo2018]](generated/attention/braindecode.modules.CBAM.html#r8389a3af090c-woo2018).                                                                                                              |
| [`ECA`](generated/attention/braindecode.modules.ECA.html#braindecode.modules.ECA)(in_channels, kernel_size)                                                                                 | Efficient Channel Attention [[R18399df6eede-Wang2021]](generated/attention/braindecode.modules.ECA.html#r18399df6eede-wang2021).                                                                                                                           |
| [`FCA`](generated/attention/braindecode.modules.FCA.html#braindecode.modules.FCA)(in_channels[, seq_len, reduction_rate, ...])                                                              | Frequency Channel Attention Networks from [[R7a6c40ff4f0b-Qin2021]](generated/attention/braindecode.modules.FCA.html#r7a6c40ff4f0b-qin2021).                                                                                                               |
| [`GCT`](generated/attention/braindecode.modules.GCT.html#braindecode.modules.GCT)(in_channels)                                                                                              | Gated Channel Transformation from [[R977e9a24fcb7-Yang2020]](generated/attention/braindecode.modules.GCT.html#r977e9a24fcb7-yang2020).                                                                                                                     |
| [`SRM`](generated/attention/braindecode.modules.SRM.html#braindecode.modules.SRM)(in_channels[, use_mlp, reduction_rate, bias])                                                             | Attention module from [[R94e1b7c716d1-Lee2019]](generated/attention/braindecode.modules.SRM.html#r94e1b7c716d1-lee2019).                                                                                                                                   |
| [`CATLite`](generated/attention/braindecode.modules.CATLite.html#braindecode.modules.CATLite)(in_channels, reduction_rate[, bias])                                                          | Modification of CAT without the convolutional layer from [[R1d30135f2545-Wu2023]](generated/attention/braindecode.modules.CATLite.html#r1d30135f2545-wu2023).                                                                                              |
| [`CrissCrossTransformerEncoderLayer`](generated/attention/braindecode.modules.CrissCrossTransformerEncoderLayer.html#braindecode.modules.CrissCrossTransformerEncoderLayer)(d_model, nhead) | **Criss-Cross Transformer Encoder Layer** implementing the criss-cross attention mechanism proposed in Wang et al. (2025) [[Rbc3ec1b36457-cbramod]](generated/attention/braindecode.modules.CrissCrossTransformerEncoderLayer.html#rbc3ec1b36457-cbramod). |
| [`EncNet`](generated/attention/braindecode.modules.EncNet.html#braindecode.modules.EncNet)(in_channels, n_codewords)                                                                        | Context Encoding for Semantic Segmentation from [[R13609999c674-Zhang2018]](generated/attention/braindecode.modules.EncNet.html#r13609999c674-zhang2018).                                                                                                  |
| [`GatherExcite`](generated/attention/braindecode.modules.GatherExcite.html#braindecode.modules.GatherExcite)(in_channels[, seq_len, ...])                                                   | Gather-Excite Networks from [[Re3d24ebdda8b-Hu2018b]](generated/attention/braindecode.modules.GatherExcite.html#re3d24ebdda8b-hu2018b).                                                                                                                    |
| [`GSoP`](generated/attention/braindecode.modules.GSoP.html#braindecode.modules.GSoP)(in_channels, reduction_rate[, bias])                                                                   | Global Second-order Pooling Convolutional Networks from [[Reb98cd67024f-Gao2018]](generated/attention/braindecode.modules.GSoP.html#reb98cd67024f-gao2018).                                                                                                |
| [`MultiHeadAttention`](generated/attention/braindecode.modules.MultiHeadAttention.html#braindecode.modules.MultiHeadAttention)(emb_size, num_heads[, ...])                                  | Multi-head self-attention block.                                                                                                                                                                                                                           |
| [`SqueezeAndExcitation`](generated/attention/braindecode.modules.SqueezeAndExcitation.html#braindecode.modules.SqueezeAndExcitation)(in_channels, reduction_rate)                           | Squeeze-and-Excitation Networks from [[R0b6baaf6da0f-Hu2018]](generated/attention/braindecode.modules.SqueezeAndExcitation.html#r0b6baaf6da0f-hu2018).                                                                                                     |

<a id="blocks"></a>

### Blocks

These modules are specialized building blocks for neural networks, including multi’layer
perceptrons (MLPs) and inception blocks.

`braindecode.modules.blocks`:

| [`MLP`](generated/blocks/braindecode.modules.MLP.html#braindecode.modules.MLP)(in_features[, hidden_features, ...])                                | Multilayer Perceptron (MLP) with GELU activation and optional dropout.                                                                                                                                                               |
|----------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`TimmAttention`](generated/blocks/braindecode.modules.TimmAttention.html#braindecode.modules.TimmAttention)(dim[, num_heads, qkv_bias, ...])      | Multi-head self-attention with timm's parameter names (`qkv`, `proj`), as in ViT/MAE/BEiT checkpoints.                                                                                                                               |
| [`TimmMlp`](generated/blocks/braindecode.modules.TimmMlp.html#braindecode.modules.TimmMlp)(in_features[, hidden_features, ...])                    | Two-layer MLP with timm's parameter names (`fc1`, `act`, `norm`, `fc2`, `drop`), as in ViT/MAE checkpoints: dropout after the activation, optional normalization before the second linear layer, and dropout after the second layer. |
| [`FeedForwardBlock`](generated/blocks/braindecode.modules.FeedForwardBlock.html#braindecode.modules.FeedForwardBlock)(emb_size, expansion, drop_p) | Feedforward network block.                                                                                                                                                                                                           |
| [`InceptionBlock`](generated/blocks/braindecode.modules.InceptionBlock.html#braindecode.modules.InceptionBlock)(branches)                          | Inception block module.                                                                                                                                                                                                              |
| [`PatchTokenizer`](generated/blocks/braindecode.modules.PatchTokenizer.html#braindecode.modules.PatchTokenizer)(patch_size, n_times[, ...])        | Tokenize an EEG signal into non-overlapping temporal patches.                                                                                                                                                                        |
| [`TDSConvEncoder`](generated/blocks/braindecode.modules.TDSConvEncoder.html#braindecode.modules.TDSConvEncoder)(num_features[, ...])               | Stack time-depth-separable convolution and feed-forward blocks.                                                                                                                                                                      |

<a id="channels"></a>

### Channels

The channel layer behind `channel_strategy=` (see [Channel strategies](models/channel_strategies.html#channel-strategies)).

`braindecode.modules.channels`:

| [`ChannelLayer`](generated/channels/braindecode.modules.ChannelLayer.html#braindecode.modules.ChannelLayer)(target, strategy[, chs_info, ...])   | Map any montage onto `target` with one matrix per montage.   |
|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|

| [`resolve_channel_positions`](generated/channels/braindecode.modules.resolve_channel_positions.html#braindecode.modules.resolve_channel_positions)(chs_info, bank[, ...])   | Positions of `chs_info` in a name -> position `bank` (REVE's bank).   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|

<a id="convolution"></a>

### Convolution

These modules implement constraints convolutional layers, including depthwise
convolutions and causal convolutions. They also include convolutional layers with
constraints and pooling layers.

`braindecode.modules.convolution`:

| [`AvgPool2dWithConv`](generated/convolution/braindecode.modules.AvgPool2dWithConv.html#braindecode.modules.AvgPool2dWithConv)(kernel_size, stride[, ...])   | Compute average pooling using a convolution, to have the dilation parameter.    |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [`CausalConv1d`](generated/convolution/braindecode.modules.CausalConv1d.html#braindecode.modules.CausalConv1d)(in_channels, out_channels, ...)              | Causal 1-dimensional convolution                                                |
| [`ChebyshevGraphConv`](generated/convolution/braindecode.modules.ChebyshevGraphConv.html#braindecode.modules.ChebyshevGraphConv)(in_features, ...)          | Apply a Chebyshev spectral convolution to graph signals.                        |
| [`CombinedConv`](generated/convolution/braindecode.modules.CombinedConv.html#braindecode.modules.CombinedConv)(in_chans[, n_filters_time, ...])             | Merged convolutional layer for temporal and spatial convs in Deep4/ShallowFBCSP |
| [`Conv1dWithConstraint`](generated/convolution/braindecode.modules.Conv1dWithConstraint.html#braindecode.modules.Conv1dWithConstraint)(\*args[, max_norm])  | 1D convolution with max-norm constraint on the weights.                         |
| [`Conv2dWithConstraint`](generated/convolution/braindecode.modules.Conv2dWithConstraint.html#braindecode.modules.Conv2dWithConstraint)(\*args[, max_norm])  | 2D convolution with max-norm constraint on the weights.                         |
| [`DepthwiseConv2d`](generated/convolution/braindecode.modules.DepthwiseConv2d.html#braindecode.modules.DepthwiseConv2d)(in_channels[, ...])                 | Depthwise convolution layer.                                                    |

<a id="dance"></a>

### DANCE

Dilated convolutional front end and Perceiver latent bottleneck from
[`DANCE`](generated/braindecode.models.DANCE.html#braindecode.models.DANCE).

`braindecode.modules.dance_modules`:

| [`Perceiver`](generated/dance_modules/braindecode.modules.Perceiver.html#braindecode.modules.Perceiver)([input_dim, num_latents, ...])       | Perceiver cross-attention bottleneck to a fixed latent grid.   |
|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------|
| [`SimpleConv`](generated/dance_modules/braindecode.modules.SimpleConv.html#braindecode.modules.SimpleConv)(in_channels[, out_channels, ...]) | Dilated temporal convolutional front end used by DANCE.        |

<a id="filter"></a>

### Filter

These modules implement Filter Bank as Layer and generalizer Gaussian layer.

`braindecode.modules.filter`:

| [`FilterBankLayer`](generated/filter/braindecode.modules.FilterBankLayer.html#braindecode.modules.FilterBankLayer)(n_chans, sfreq[, ...])                          | Apply multiple band-pass filters to generate multiview signal representation.                                                                                                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`GeneralizedGaussianFilter`](generated/filter/braindecode.modules.GeneralizedGaussianFilter.html#braindecode.modules.GeneralizedGaussianFilter)(in_channels, ...) | Generalized Gaussian Filter from Ludwig et al (2024) [[Raf65b68c9f5f-eegminer]](generated/filter/braindecode.modules.GeneralizedGaussianFilter.html#raf65b68c9f5f-eegminer). |

<a id="layers"></a>

### Layers

These modules implement various types of layers, including dropout layers, normalization
layers, and time’distributed layers. They also include layers for handling different
input shapes and dimensions.

`braindecode.modules.layers`:

| [`ChannelMerger`](generated/layers/braindecode.modules.ChannelMerger.html#braindecode.modules.ChannelMerger)([out_channels, pos_dim, ...])                                     | Spatial Fourier-attention merge: `n_chans` -> `out_channels`.                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`Chomp1d`](generated/layers/braindecode.modules.Chomp1d.html#braindecode.modules.Chomp1d)(chomp_size)                                                                         | Remove samples from the end of a sequence.                                                                                                                                                                                           |
| [`DropPath`](generated/layers/braindecode.modules.DropPath.html#braindecode.modules.DropPath)([drop_prob])                                                                     | Drop paths, also known as Stochastic Depth, per sample.                                                                                                                                                                              |
| [`PostNormResidual`](generated/layers/braindecode.modules.PostNormResidual.html#braindecode.modules.PostNormResidual)(module, dim, drop_prob)                                  | Post-norm residual connection `LayerNorm(dropout(module(x)) + x)`.                                                                                                                                                                   |
| [`PreNormBlock`](generated/layers/braindecode.modules.PreNormBlock.html#braindecode.modules.PreNormBlock)(dim, attn, mlp[, norm_layer, ...])                                   | Pre-norm transformer block with timm's parameter names.                                                                                                                                                                              |
| [`PreNormTransformerBlock`](generated/layers/braindecode.modules.PreNormTransformerBlock.html#braindecode.modules.PreNormTransformerBlock)(dim, attn, ffn, ...)                | Pre-norm transformer block as a plain `Sequential` of two residuals.                                                                                                                                                                 |
| [`PostNormTransformerBlock`](generated/layers/braindecode.modules.PostNormTransformerBlock.html#braindecode.modules.PostNormTransformerBlock)(dim, attn, ffn, ...)             | Post-norm transformer block: `attention` then `feed_forward`, each a [`PostNormResidual`](generated/layers/braindecode.modules.PostNormResidual.html#braindecode.modules.PostNormResidual) (`LayerNorm(dropout(sub-layer(x)) + x)`). |
| [`LearnedPositionalEncoding`](generated/layers/braindecode.modules.LearnedPositionalEncoding.html#braindecode.modules.LearnedPositionalEncoding)(length, dim[, ...])           | Learned additive positional encoding, `dropout(x + encoding[:, :seq])`.                                                                                                                                                              |
| [`SinusoidalPositionalEncoding`](generated/layers/braindecode.modules.SinusoidalPositionalEncoding.html#braindecode.modules.SinusoidalPositionalEncoding)(max_len, dim[, ...]) | Fixed sinusoidal positional encoding, `dropout(x + pe[:, :seq])`.                                                                                                                                                                    |
| [`Residual`](generated/layers/braindecode.modules.Residual.html#braindecode.modules.Residual)(fn[, drop_path])                                                                 | Residual connection `x + drop_path(fn(x))`.                                                                                                                                                                                          |
| [`Ensure4d`](generated/layers/braindecode.modules.Ensure4d.html#braindecode.modules.Ensure4d)(\*args, \*\*kwargs)                                                              | Ensure the input tensor has 4 dimensions.                                                                                                                                                                                            |
| [`FourierEmb`](generated/layers/braindecode.modules.FourierEmb.html#braindecode.modules.FourierEmb)([dimension, margin])                                                       | 2D Fourier positional embedding over electrode `(x, y)` in `[0, 1]`.                                                                                                                                                                 |
| [`SqueezeFinalOutput`](generated/layers/braindecode.modules.SqueezeFinalOutput.html#braindecode.modules.SqueezeFinalOutput)()                                                  | Removes empty dimension at end and potentially removes empty time dimension.                                                                                                                                                         |
| [`SubjectLayers`](generated/layers/braindecode.modules.SubjectLayers.html#braindecode.modules.SubjectLayers)(in_channels, out_channels, ...)                                   | Per-subject linear transformation layer.                                                                                                                                                                                             |
| [`TimeDistributed`](generated/layers/braindecode.modules.TimeDistributed.html#braindecode.modules.TimeDistributed)(module)                                                     | Apply module on multiple windows.                                                                                                                                                                                                    |

<a id="linear"></a>

### Linear

These modules implement linear layers with various constraints and initializations. They
include linear layers with max’norm constraints and linear layers with specific
initializations.

`braindecode.modules.linear`:

| [`LinearWithConstraint`](generated/linear/braindecode.modules.LinearWithConstraint.html#braindecode.modules.LinearWithConstraint)(\*args[, max_norm])   | Linear layer with max-norm constraint on the weights.   |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| [`MaxNormLinear`](generated/linear/braindecode.modules.MaxNormLinear.html#braindecode.modules.MaxNormLinear)(in_features, out_features[, ...])          | Linear layer with MaxNorm constraining on weights.      |

<a id="parametrization"></a>

### Parametrization

Max-norm weight parametrizations for linear and convolutional layers.

`braindecode.modules.parametrization`:

| [`MaxNorm`](generated/parametrization/braindecode.modules.MaxNorm.html#braindecode.modules.MaxNorm)([max_norm_val, eps])                         | Max-norm constraint on the weights of each output unit.                           |
|--------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [`MaxNormParametrize`](generated/parametrization/braindecode.modules.MaxNormParametrize.html#braindecode.modules.MaxNormParametrize)([max_norm]) | Enforce a max‑norm constraint on the rows of a weight tensor via parametrization. |

<a id="quantization"></a>

### Quantization

These modules implement the vector quantizers of the tokenizer models, such as
[`NeuroRVQTokenizer`](generated/braindecode.models.NeuroRVQTokenizer.html#braindecode.models.NeuroRVQTokenizer).

`braindecode.modules.quantization`:

| [`EMACodebook`](generated/quantization/braindecode.modules.EMACodebook.html#braindecode.modules.EMACodebook)(dim, codebook_size[, decay, ...])                           | EMA-updated Euclidean codebook.                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| [`VectorQuantizer`](generated/quantization/braindecode.modules.VectorQuantizer.html#braindecode.modules.VectorQuantizer)(dim, codebook_size[, ...])                      | Single-layer vector quantisation with optional rotation-trick STE. |
| [`ResidualVectorQuantizer`](generated/quantization/braindecode.modules.ResidualVectorQuantizer.html#braindecode.modules.ResidualVectorQuantizer)(dim, codebook_dim, ...) | Residual vector quantisation with L2-normalisation.                |

<a id="seanet"></a>

### SEANet

The EnCodec SEANet convolutional encoder and decoder, with their blocks, shared by the
codec models (BrainOmni, BBL).

`braindecode.modules.seanet`:

| [`SEANetConv1d`](generated/seanet/braindecode.modules.SEANetConv1d.html#braindecode.modules.SEANetConv1d)(in_channels, out_channels, ...)                        | Weight-normed Conv1d with EnCodec's reflect padding.                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`SEANetConvTranspose1d`](generated/seanet/braindecode.modules.SEANetConvTranspose1d.html#braindecode.modules.SEANetConvTranspose1d)(in_channels, ...[, causal]) | Weight-normed ConvTranspose1d trimmed as EnCodec (all on the right if causal).                                                                       |
| [`SEANetDecoder`](generated/seanet/braindecode.modules.SEANetDecoder.html#braindecode.modules.SEANetDecoder)(dim, n_filters, ratios, ...[, ...])                 | Mirror of [`SEANetEncoder`](generated/seanet/braindecode.modules.SEANetEncoder.html#braindecode.modules.SEANetEncoder) with transposed convolutions. |
| [`SEANetEncoder`](generated/seanet/braindecode.modules.SEANetEncoder.html#braindecode.modules.SEANetEncoder)(dim, n_filters, ratios, ...[, ...])                 | EnCodec SEANet encoder: `(N, in_channels, L) -> (N, dim, L / prod(ratios))`.                                                                         |
| [`SEANetLSTM`](generated/seanet/braindecode.modules.SEANetLSTM.html#braindecode.modules.SEANetLSTM)(dimension)                                                   | Two-layer LSTM with a skip connection over `(batch, dim, time)`.                                                                                     |
| [`SEANetResBlock`](generated/seanet/braindecode.modules.SEANetResBlock.html#braindecode.modules.SEANetResBlock)(dim[, dilation, compress, ...])                  | `ELU -> conv3 -> ELU -> conv1` plus a 1x1 conv (or identity) shortcut.                                                                               |

<a id="spatial-temporal"></a>

### Spatial-temporal

The attention block that works over time with rotary positions on one half of the
features and over the channels on the other, shared by BrainOmni and MEGXL.

`braindecode.modules.spatial_temporal`:

| [`SpatialTemporalBlock`](generated/spatial_temporal/braindecode.modules.SpatialTemporalBlock.html#braindecode.modules.SpatialTemporalBlock)(n_dim, n_head, dropout)   | Temporal attention (RoPE) on one feature half, spatial on the other.   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|

<a id="stats"></a>

### Stats

These modules implement statistical layers, including layers for calculating the mean,
standard deviation, and variance of input data. They also include layers for calculating
the log power and log variance of input data. Mostly used on FilterBank models.

`braindecode.modules.stats`:

| [`ChannelScaler`](generated/stats/braindecode.modules.ChannelScaler.html#braindecode.modules.ChannelScaler)([method, dim, eps])   | Normalize each window with a function of `braindecode.functional`.           |
|-----------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [`StatLayer`](generated/stats/braindecode.modules.StatLayer.html#braindecode.modules.StatLayer)(stat_fn, dim[, keepdim, ...])     | Generic layer to compute a statistical function along a specified dimension. |

| [`LogPowerLayer`](generated/stats/braindecode.modules.LogPowerLayer.html#braindecode.modules.LogPowerLayer)   | Generic layer to compute a statistical function along a specified dimension.   |
|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [`LogVarLayer`](generated/stats/braindecode.modules.LogVarLayer.html#braindecode.modules.LogVarLayer)         | Generic layer to compute a statistical function along a specified dimension.   |
| [`MaxLayer`](generated/stats/braindecode.modules.MaxLayer.html#braindecode.modules.MaxLayer)                  | Generic layer to compute a statistical function along a specified dimension.   |
| [`MeanLayer`](generated/stats/braindecode.modules.MeanLayer.html#braindecode.modules.MeanLayer)               | Generic layer to compute a statistical function along a specified dimension.   |
| [`StdLayer`](generated/stats/braindecode.modules.StdLayer.html#braindecode.modules.StdLayer)                  | Generic layer to compute a statistical function along a specified dimension.   |
| [`VarLayer`](generated/stats/braindecode.modules.VarLayer.html#braindecode.modules.VarLayer)                  | Generic layer to compute a statistical function along a specified dimension.   |

<a id="utilities"></a>

### Utilities

These modules implement various utility functions and classes for change to cropped
model.

`braindecode.modules.util`:

| [`aggregate_probas`](generated/util/braindecode.modules.aggregate_probas.html#braindecode.modules.aggregate_probas)(logits[, n_windows_stride])   | Aggregate predicted probabilities with self-ensembling.   |
|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|

<a id="wrappers"></a>

### Wrappers

Use [`Expression`](generated/wrapper/braindecode.modules.Expression.html#braindecode.modules.Expression) to apply a callable during the forward pass.

Braindecode 2.2 removed `IntermediateOutputWrapper`. To inspect intermediate
activations, attach a [`register_forward_hook()`](https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html#torch.nn.Module.register_forward_hook) to the layer of
interest. For older code, see the [2.1 wrapper documentation](https://braindecode.org/2.1/generated/wrapper/braindecode.modules.IntermediateOutputWrapper.html).

`braindecode.modules.wrapper`:

| [`Expression`](generated/wrapper/braindecode.modules.Expression.html#braindecode.modules.Expression)(expression_fn)   | Compute given expression on forward pass.   |
|-----------------------------------------------------------------------------------------------------------------------|---------------------------------------------|

<a id="functional"></a>

## Functional

`braindecode.functional`:

The functional module contains various functions that can be used like functional API.

| [`check_ch_mask`](generated/braindecode.functional.check_ch_mask.html#braindecode.functional.check_ch_mask)(ch_mask, x)                                                          | Validate the channel mask of a padded batch.                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`check_n_chans`](generated/braindecode.functional.check_n_chans.html#braindecode.functional.check_n_chans)(x, n_chans, model[, hint])                                           | Check that the input has the channels a model was built for.                                                                                                      |
| [`daubechies_filters`](generated/braindecode.functional.daubechies_filters.html#braindecode.functional.daubechies_filters)(n_vanishing)                                          | Daubechies `db<n_vanishing>` wavelet decomposition filters.                                                                                                       |
| [`derivation_matrix`](generated/braindecode.functional.derivation_matrix.html#braindecode.functional.derivation_matrix)(ch_names[, electrodes])                                  | Each channel as a row over electrode potentials.                                                                                                                  |
| [`drop_path`](generated/braindecode.functional.drop_path.html#braindecode.functional.drop_path)(x[, drop_prob, training, ...])                                                   | Drop paths (Stochastic Depth) per sample.                                                                                                                         |
| [`dwt_max_level`](generated/braindecode.functional.dwt_max_level.html#braindecode.functional.dwt_max_level)(n_times, filter_len)                                                 | Maximum number of discrete wavelet decomposition levels.                                                                                                          |
| [`exact_derivation`](generated/braindecode.functional.exact_derivation.html#braindecode.functional.exact_derivation)(target, inputs[, atol])                                     | `W` with `W @ x` the `target` channels, from the `inputs` `x`.                                                                                                    |
| [`fft_conv1d`](generated/braindecode.functional.fft_conv1d.html#braindecode.functional.fft_conv1d)(x, weight[, bias])                                                            | `F.conv1d(x, weight, bias, padding="same")` computed with FFTs.                                                                                                   |
| [`glorot_weight_zero_bias`](generated/braindecode.functional.glorot_weight_zero_bias.html#braindecode.functional.glorot_weight_zero_bias)(model)                                 | Set the weights of BatchNorm layers to one and all biases to zero.                                                                                                |
| [`hilbert_freq`](generated/braindecode.functional.hilbert_freq.html#braindecode.functional.hilbert_freq)(x[, forward_fourier, n_times])                                          | Compute the Hilbert transform using PyTorch, separating the real and imaginary parts.                                                                             |
| [`identity`](generated/braindecode.functional.identity.html#braindecode.functional.identity)(x)                                                                                  | Return `x` unchanged.                                                                                                                                             |
| [`iou_1d`](generated/braindecode.functional.iou_1d.html#braindecode.functional.iou_1d)(s1, e1, s2, e2[, eps])                                                                    | ELEMENTWISE 1-D temporal IoU.                                                                                                                                     |
| [`masked_group_norm`](generated/braindecode.functional.masked_group_norm.html#braindecode.functional.masked_group_norm)(x, num_groups[, mask, ...])                              | Group normalization with statistics over the entries a mask flags.                                                                                                |
| [`masked_mean`](generated/braindecode.functional.masked_mean.html#braindecode.functional.masked_mean)(x, mask, dim)                                                              | Mean over `dim` of the entries a mask flags.                                                                                                                      |
| [`pack_channels`](generated/braindecode.functional.pack_channels.html#braindecode.functional.pack_channels)(x[, ch_mask])                                                        | Merge the batch and channel axes and drop the padded channels.                                                                                                    |
| [`pad_or_crop_to_patches`](generated/braindecode.functional.pad_or_crop_to_patches.html#braindecode.functional.pad_or_crop_to_patches)(x, patch_size[, ...])                     | Right zero-pad or crop the last axis so the patches tile it.                                                                                                      |
| [`pairwise_iou_1d`](generated/braindecode.functional.pairwise_iou_1d.html#braindecode.functional.pairwise_iou_1d)(s1, e1, s2, e2[, eps])                                         | PAIRWISE 1-D temporal IoU.                                                                                                                                        |
| [`patch_count`](generated/braindecode.functional.patch_count.html#braindecode.functional.patch_count)(n_times, patch_size[, ...])                                                | Number of patches cut from `n_times` samples.                                                                                                                     |
| [`plv_time`](generated/braindecode.functional.plv_time.html#braindecode.functional.plv_time)(x[, forward_fourier, epsilon, n_times])                                             | Compute the Phase Locking Value (PLV) metric in the time domain.                                                                                                  |
| [`prefer_fft_conv`](generated/braindecode.functional.prefer_fft_conv.html#braindecode.functional.prefer_fft_conv)(x, kernel_size)                                                | Whether [`fft_conv1d()`](generated/braindecode.functional.fft_conv1d.html#braindecode.functional.fft_conv1d) is expected to beat a direct convolution.            |
| [`rescale_parameter`](generated/braindecode.functional.rescale_parameter.html#braindecode.functional.rescale_parameter)(param, layer_id)                                         | Recaling the l-th transformer layer.                                                                                                                              |
| [`init_weights_`](generated/braindecode.functional.init_weights_.html#braindecode.functional.init_weights_)(module[, weights, norms, ...])                                       | Initialize one module by layer type; apply to a model with `model.apply`.                                                                                         |
| [`apply_rotary`](generated/braindecode.functional.apply_rotary.html#braindecode.functional.apply_rotary)(x, cos, sin[, interleaved])                                             | Rotate `x` by the angles whose cosine and sine are given.                                                                                                         |
| [`robust_scale`](generated/braindecode.functional.robust_scale.html#braindecode.functional.robust_scale)(x[, dim, eps])                                                          | Center `x` on its median and divide by its interquartile range along `dim`.                                                                                       |
| [`rotary_angles`](generated/braindecode.functional.rotary_angles.html#braindecode.functional.rotary_angles)(positions, inv_freq[, interleaved])                                  | Rotation angles of each position, laid out to match the feature layout.                                                                                           |
| [`rotary_frequencies`](generated/braindecode.functional.rotary_frequencies.html#braindecode.functional.rotary_frequencies)(head_dim[, base, device, ...])                        | Inverse frequencies of a rotary embedding, `1 / base ** (2 i / head_dim)`.                                                                                        |
| [`rotate_half`](generated/braindecode.functional.rotate_half.html#braindecode.functional.rotate_half)(x)                                                                         | Rotate the two feature halves from `(a, b)` to `(-b, a)`.                                                                                                         |
| [`rotate_pairs`](generated/braindecode.functional.rotate_pairs.html#braindecode.functional.rotate_pairs)(x)                                                                      | Rotate adjacent feature pairs from `(a, b)` to `(-b, a)`.                                                                                                         |
| [`safe_log`](generated/braindecode.functional.safe_log.html#braindecode.functional.safe_log)(x[, eps])                                                                           | Prevents $log(0)$ by using $log(max(x, eps))$.                                                                                                                    |
| [`scaled_dot_product_attention`](generated/braindecode.functional.scaled_dot_product_attention.html#braindecode.functional.scaled_dot_product_attention)(query, key, value)      | `F.scaled_dot_product_attention`, or the textbook op order (`exact`).                                                                                             |
| [`sinusoidal_positional_encoding`](generated/braindecode.functional.sinusoidal_positional_encoding.html#braindecode.functional.sinusoidal_positional_encoding)(n_positions, dim) | Fixed sine/cosine positional-encoding table of shape `(n_positions, dim)`.                                                                                        |
| [`spectral_input`](generated/braindecode.functional.spectral_input.html#braindecode.functional.spectral_input)(x[, dtype])                                                       | Prepare `x` for an FFT, STFT or eigendecomposition.                                                                                                               |
| [`square`](generated/braindecode.functional.square.html#braindecode.functional.square)(x)                                                                                        | Square each element of `x`.                                                                                                                                       |
| [`unpack_channels`](generated/braindecode.functional.unpack_channels.html#braindecode.functional.unpack_channels)(x, ch_mask, n_chans)                                           | Split the output of [`pack_channels()`](generated/braindecode.functional.pack_channels.html#braindecode.functional.pack_channels) back into samples and channels. |
| [`wavelet_decomposition`](generated/braindecode.functional.wavelet_decomposition.html#braindecode.functional.wavelet_decomposition)(x, filters[, n_levels])                      | Multilevel discrete wavelet decomposition with periodic boundary.                                                                                                 |
| [`zscore`](generated/braindecode.functional.zscore.html#braindecode.functional.zscore)(x[, dim, eps, min_std, correction])                                                       | Standardize `x` along `dim` with its own mean and standard deviation.                                                                                             |

<a id="datasets"></a>

## Datasets

`braindecode.datasets`:

Pytorch Datasets structure for common EEG datasets, and function to create the dataset
from several different data formats. The options available are: Numpy Arrays, MNE
Raw and MNE Epochs.

<a id="base-classes"></a>

### Base classes

| [`BaseConcatDataset`](generated/braindecode.datasets.BaseConcatDataset.html#braindecode.datasets.BaseConcatDataset)(list_of_ds[, ...])    | A base class for concatenated datasets.                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| [`RecordDataset`](generated/braindecode.datasets.RecordDataset.html#braindecode.datasets.RecordDataset)([description, transform])         | Base class for single-recording Braindecode datasets.                            |
| [`RawDataset`](generated/braindecode.datasets.RawDataset.html#braindecode.datasets.RawDataset)(raw[, description, target_name, ...])      | Returns samples from an mne.io.Raw object along with a target.                   |
| [`EEGWindowsDataset`](generated/braindecode.datasets.EEGWindowsDataset.html#braindecode.datasets.EEGWindowsDataset)(raw, metadata[, ...]) | Returns windows from an mne.Raw object, its window indices, along with a target. |
| [`WindowsDataset`](generated/braindecode.datasets.WindowsDataset.html#braindecode.datasets.WindowsDataset)(windows[, description, ...])   | Returns windows from an mne.Epochs object along with a target.                   |

<a id="common-datasets"></a>

### Common Datasets

| [`BCICompetitionIVDataset4`](generated/braindecode.datasets.BCICompetitionIVDataset4.html#braindecode.datasets.BCICompetitionIVDataset4)([subject_ids])               | BCI competition IV dataset 4.                              |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| [`BNCI2014_001`](generated/braindecode.datasets.BNCI2014_001.html#braindecode.datasets.BNCI2014_001)(subject_ids)                                                     | BNCI 2014-001 Motor Imagery dataset.                       |
| [`CHBMIT`](generated/braindecode.datasets.CHBMIT.html#braindecode.datasets.CHBMIT)([root])                                                                            | The Children's Hospital Boston EEG Dataset.                |
| [`HGD`](generated/braindecode.datasets.HGD.html#braindecode.datasets.HGD)(subject_ids)                                                                                | High-gamma dataset described in Schirrmeister et al. 2017. |
| [`MOABBDataset`](generated/braindecode.datasets.MOABBDataset.html#braindecode.datasets.MOABBDataset)(dataset_name[, subject_ids, ...])                                | A class for moabb datasets.                                |
| [`NMT`](generated/braindecode.datasets.NMT.html#braindecode.datasets.NMT)([path, target_name, recording_ids, ...])                                                    | The NMT Scalp EEG Dataset.                                 |
| [`SleepPhysionet`](generated/braindecode.datasets.SleepPhysionet.html#braindecode.datasets.SleepPhysionet)([subject_ids, recording_ids, ...])                         | Sleep Physionet dataset.                                   |
| [`SIENA`](generated/braindecode.datasets.SIENA.html#braindecode.datasets.SIENA)([root])                                                                               | The Siena EEG Dataset.                                     |
| [`SleepPhysionetChallenge2018`](generated/braindecode.datasets.SleepPhysionetChallenge2018.html#braindecode.datasets.SleepPhysionetChallenge2018)([subject_ids, ...]) | Physionet Challenge 2018 polysomnography dataset.          |
| [`TUH`](generated/braindecode.datasets.TUH.html#braindecode.datasets.TUH)(path[, recording_ids, target_name, ...])                                                    | Temple University Hospital (TUH) EEG Corpus.               |
| [`TUHAbnormal`](generated/braindecode.datasets.TUHAbnormal.html#braindecode.datasets.TUHAbnormal)(path[, recording_ids, ...])                                         | Temple University Hospital (TUH) Abnormal EEG Corpus.      |
| [`TUHEvents`](generated/braindecode.datasets.TUHEvents.html#braindecode.datasets.TUHEvents)(path[, recording_ids, ...])                                               | Temple University Hospital (TUH) EEG Event Corpus.         |

<a id="batch-collation"></a>

### Batch collation

| [`pad_channels_collate`](generated/braindecode.datasets.pad_channels_collate.html#braindecode.datasets.pad_channels_collate)(batch[, pad_value, ...])   | Collate variable-channel windows by padding channels to the batch maximum.   |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|

<a id="dataset-builders-functions"></a>

### Dataset Builders Functions

Functions to create datasets from different data formats

| [`create_from_X_y`](generated/braindecode.datasets.create_from_X_y.html#braindecode.datasets.create_from_X_y)(X, y, drop_last_window, sfreq)            | Create a BaseConcatDataset of WindowsDatasets from X and y to be used for.   |
|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [`create_from_mne_raw`](generated/braindecode.datasets.create_from_mne_raw.html#braindecode.datasets.create_from_mne_raw)(raws, ...[, ...])             | Create WindowsDatasets from mne.RawArrays.                                   |
| [`create_from_mne_epochs`](generated/braindecode.datasets.create_from_mne_epochs.html#braindecode.datasets.create_from_mne_epochs)(list_of_epochs, ...) | Create WindowsDatasets from mne.Epochs.                                      |

<a id="bids-integration"></a>

#### BIDS Integration

`braindecode.datasets.bids`:

The BIDS subpackage provides tools for working with BIDS-formatted EEG data, including
dataset loading and Hugging Face Hub push/pull functionality.

| [`BIDSDataset`](generated/braindecode.datasets.bids.BIDSDataset.html#braindecode.datasets.bids.BIDSDataset)(root[, subjects, sessions, ...])                     | Dataset for loading BIDS.                                                                                                             |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| [`BIDSEpochsDataset`](generated/braindecode.datasets.bids.BIDSEpochsDataset.html#braindecode.datasets.bids.BIDSEpochsDataset)(\*args, \*\*kwargs)                | **Experimental** dataset for loading [`mne.Epochs`](https://mne.tools/stable/generated/mne.Epochs.html#mne.Epochs) organised in BIDS. |
| [`BIDSIterableDataset`](generated/braindecode.datasets.bids.BIDSIterableDataset.html#braindecode.datasets.bids.BIDSIterableDataset)(reader_fn[, pool_size, ...]) | Dataset for loading BIDS.                                                                                                             |
| [`HubDatasetMixin`](generated/braindecode.datasets.bids.HubDatasetMixin.html#braindecode.datasets.bids.HubDatasetMixin)()                                        | Mixin class for Hugging Face Hub integration with EEG datasets.                                                                       |

<a id="preprocessing"></a>

### Preprocessing

`braindecode.preprocessing`:

<a id="core-functions"></a>

### Core Functions

| [`preprocess`](generated/braindecode.preprocessing.preprocess.html#braindecode.preprocessing.preprocess)(concat_ds, preprocessors[, ...])                                                      | Apply preprocessors to a concat dataset.                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| [`Preprocessor`](generated/braindecode.preprocessing.Preprocessor.html#braindecode.preprocessing.Preprocessor)(fn, \*[, apply_on_array])                                                       | Preprocessor for an MNE Raw or Epochs object.                         |
| [`create_windows_from_events`](generated/braindecode.preprocessing.create_windows_from_events.html#braindecode.preprocessing.create_windows_from_events)(concat_ds[, ...])                     | Create windows based on events in mne.Raw.                            |
| [`create_fixed_length_windows`](generated/braindecode.preprocessing.create_fixed_length_windows.html#braindecode.preprocessing.create_fixed_length_windows)(concat_ds[, ...])                  | Windower that creates sliding windows.                                |
| [`create_windows_from_target_channels`](generated/braindecode.preprocessing.create_windows_from_target_channels.html#braindecode.preprocessing.create_windows_from_target_channels)(concat_ds) | Create windows ending at non-`NaN` samples in `misc` target channels. |
| [`exponential_moving_demean`](generated/braindecode.preprocessing.exponential_moving_demean.html#braindecode.preprocessing.exponential_moving_demean)(data[, ...])                             | Perform exponential moving demeaning.                                 |
| [`exponential_moving_standardize`](generated/braindecode.preprocessing.exponential_moving_standardize.html#braindecode.preprocessing.exponential_moving_standardize)(data[, ...])              | Perform exponential moving standardization.                           |
| [`filterbank`](generated/braindecode.preprocessing.filterbank.html#braindecode.preprocessing.filterbank)(raw, frequency_bands[, ...])                                                          | Applies multiple bandpass filters to the signals in raw.              |

<a id="reviewing-independent-components"></a>

### Reviewing independent components

| [`ICLabel`](generated/braindecode.preprocessing.ICLabel.html#braindecode.preprocessing.ICLabel)([variant])   | ICLabel from Pion-Tonachini et al. (2019) [[Rfba2d14cb7dc-iclabel2019]](generated/braindecode.preprocessing.ICLabel.html#rfba2d14cb7dc-iclabel2019).   |
|--------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|

Use [`ICLabel`](generated/braindecode.preprocessing.ICLabel.html#braindecode.preprocessing.ICLabel) to review seven probabilities per EEG component before windowing.
For the default network, MNE-ICALabel also provides `iclabel_label_components(inst,
ica, inplace=False)`. For a specific eye or heart artifact with a reference channel,
MNE’s `ICA.find_bads_eog` or `ICA.find_bads_ecg` can instead rank components against
the reference. Inspect candidates before applying exclusions. Keep the ICA fit and any
data-driven selection of thresholds within the training split when evaluating an
inductive decoder.

<a id="channel-scaling-preprocessing"></a>

<a id="scaling-eeg-epochs"></a>

#### Scaling EEG epochs

For NumPy epochs, reshape each channel and window into a row of time samples.
Scikit-learn can then normalize each row to unit length or scale it by a percentile
range.

```python
from sklearn.preprocessing import normalize, robust_scale

rows = X.reshape(-1, X.shape[-1])  # X has shape (epochs, channels, time)
unit = normalize(rows, norm="l2").reshape(X.shape)
robust = robust_scale(rows, axis=1, quantile_range=(10, 90)).reshape(X.shape)
```

Use `norm="l1"` or `norm="max"` for L1 or max-absolute scaling. For mean-centering,
use [`sklearn.preprocessing.scale()`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.scale.html#sklearn.preprocessing.scale) with `axis=1` and `with_std=False`. To learn
one transform per channel across training epochs, fit the estimator through MNE once per
training split.

```python
from mne.decoding import UnsupervisedSpatialFilter
from sklearn.preprocessing import QuantileTransformer

scaler = UnsupervisedSpatialFilter(QuantileTransformer(), average=False)
scaler.fit(X_train)
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

[`sklearn.preprocessing.PowerTransformer`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PowerTransformer.html#sklearn.preprocessing.PowerTransformer) works in the same pipeline for
Yeo–Johnson or, on strictly positive data, Box–Cox scaling.

These normalizations take statistics from many windows, so they belong in preprocessing
rather than in a model:

- [`mne.decoding.Scaler`](https://mne.tools/stable/generated/mne.decoding.Scaler.html#mne.decoding.Scaler) with `scalings="mean"` or `"median"` fits one
  standard or robust scaler per channel on all training epochs and time points.
- [`exponential_moving_standardize()`](generated/braindecode.preprocessing.exponential_moving_standardize.html#braindecode.preprocessing.exponential_moving_standardize) standardizes each
  sample with running statistics of the past samples only.
- Euclidean alignment (He and Wu, 2018, [https://arxiv.org/abs/1808.05464](https://arxiv.org/abs/1808.05464)) whitens each
  session with its mean spatial covariance; the REVE sparse-autoencoder example applies
  MOABB’s `EuclideanAlignment`. `pyriemann.transfer.TLCenter` recenters covariance
  matrices in the same way.

<a id="eegprep-pipeline"></a>

### EEGPrep Pipeline

| [`EEGPrep`](generated/braindecode.preprocessing.EEGPrep.html#braindecode.preprocessing.EEGPrep)(\*[, resample_to, flatline_maxdur, ...])                                          | Preprocessor for an MNE Raw object that applies the EEGPrep pipeline.                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| [`ReinterpolateRemovedChannels`](generated/braindecode.preprocessing.ReinterpolateRemovedChannels.html#braindecode.preprocessing.ReinterpolateRemovedChannels)(\*[, force_dtype]) | Reinterpolate previously removed EEG channels to restore original channel set.                    |
| [`RemoveBadChannels`](generated/braindecode.preprocessing.RemoveBadChannels.html#braindecode.preprocessing.RemoveBadChannels)(\*[, corr_threshold, ...])                          | Removes EEG channels with problematic data; variant that uses channel locations.                  |
| [`RemoveBadChannelsNoLocs`](generated/braindecode.preprocessing.RemoveBadChannelsNoLocs.html#braindecode.preprocessing.RemoveBadChannelsNoLocs)(\*[, min_corr, ...])              | Remove EEG channels with problematic data; variant that does not use channel locations.           |
| [`RemoveBadWindows`](generated/braindecode.preprocessing.RemoveBadWindows.html#braindecode.preprocessing.RemoveBadWindows)(\*[, max_bad_channels, ...])                           | Remove periods with abnormally high-power content from continuous data.                           |
| [`RemoveBursts`](generated/braindecode.preprocessing.RemoveBursts.html#braindecode.preprocessing.RemoveBursts)(\*[, cutoff, window_len, ...])                                     | Run the Artifact Subspace Reconstruction (ASR) method on EEG data to remove burst-type artifacts. |
| [`RemoveCommonAverageReference`](generated/braindecode.preprocessing.RemoveCommonAverageReference.html#braindecode.preprocessing.RemoveCommonAverageReference)(\*[, force_dtype]) | Subtracts the common average reference from the EEG data (EEGPrep version).                       |
| [`RemoveDCOffset`](generated/braindecode.preprocessing.RemoveDCOffset.html#braindecode.preprocessing.RemoveDCOffset)(\*[, force_dtype])                                           | Remove the DC offset from the EEG data by subtracting the per-channel median.                     |
| [`RemoveDrifts`](generated/braindecode.preprocessing.RemoveDrifts.html#braindecode.preprocessing.RemoveDrifts)([transition, attenuation, method])                                 | Remove drifts from the EEG data using a forward-backward high-pass filter.                        |
| [`RemoveFlatChannels`](generated/braindecode.preprocessing.RemoveFlatChannels.html#braindecode.preprocessing.RemoveFlatChannels)(\*[, ...])                                       | Removes EEG channels that flat-line for extended periods of time.                                 |

<a id="signal-processing"></a>

### Signal Processing

| [`Resample`](generated/braindecode.preprocessing.Resample.html#braindecode.preprocessing.Resample)(sfreq, \*[, npad, window, ...])                                                 | Braindecode preprocessor wrapper for [`resample()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.resample).                                                                                             |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`Resampling`](generated/braindecode.preprocessing.Resampling.html#braindecode.preprocessing.Resampling)(sfreq)                                                                    | Resample the data to a specified rate (EEGPrep version).                                                                                                                                                                 |
| [`Filter`](generated/braindecode.preprocessing.Filter.html#braindecode.preprocessing.Filter)(l_freq, h_freq[, picks, ...])                                                         | Braindecode preprocessor wrapper for [`filter()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.filter).                                                                                                 |
| [`FilterData`](generated/braindecode.preprocessing.FilterData.html#braindecode.preprocessing.FilterData)(sfreq, l_freq, h_freq[, picks, ...])                                      | Braindecode preprocessor wrapper for [`filter_data()`](https://mne.tools/stable/generated/mne.filter.filter_data.html#mne.filter.filter_data).                                                                           |
| [`NotchFilter`](generated/braindecode.preprocessing.NotchFilter.html#braindecode.preprocessing.NotchFilter)(freqs[, picks, filter_length, ...])                                    | Braindecode preprocessor wrapper for [`notch_filter()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.notch_filter).                                                                                     |
| [`SavgolFilter`](generated/braindecode.preprocessing.SavgolFilter.html#braindecode.preprocessing.SavgolFilter)(h_freq[, verbose])                                                  | Braindecode preprocessor wrapper for [`savgol_filter()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.savgol_filter).                                                                                   |
| [`ApplyHilbert`](generated/braindecode.preprocessing.ApplyHilbert.html#braindecode.preprocessing.ApplyHilbert)([picks, envelope, n_jobs, ...])                                     | Braindecode preprocessor wrapper for [`apply_hilbert()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.apply_hilbert).                                                                                   |
| [`Rescale`](generated/braindecode.preprocessing.Rescale.html#braindecode.preprocessing.Rescale)(scalings, \*[, verbose])                                                           | Braindecode preprocessor wrapper for [`rescale()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.rescale).                                                                                               |
| [`OversampledTemporalProjection`](generated/braindecode.preprocessing.OversampledTemporalProjection.html#braindecode.preprocessing.OversampledTemporalProjection)([duration, ...]) | Braindecode preprocessor wrapper for [`oversampled_temporal_projection()`](https://mne.tools/stable/generated/mne.preprocessing.oversampled_temporal_projection.html#mne.preprocessing.oversampled_temporal_projection). |

<a id="channel-management"></a>

### Channel Management

| [`Pick`](generated/braindecode.preprocessing.Pick.html#braindecode.preprocessing.Pick)(picks[, exclude, verbose])                                                                  | Braindecode preprocessor wrapper for [`pick()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.pick).                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`PickChannels`](generated/braindecode.preprocessing.PickChannels.html#braindecode.preprocessing.PickChannels)(ch_names[, ordered, verbose])                                       | Braindecode preprocessor wrapper for [`pick_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.pick_channels).                                                                                |
| [`PickTypes`](generated/braindecode.preprocessing.PickTypes.html#braindecode.preprocessing.PickTypes)([meg, eeg, stim, eog, ecg, emg, ...])                                        | Braindecode preprocessor wrapper for [`pick_types()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.pick_types).                                                                                      |
| [`DropChannels`](generated/braindecode.preprocessing.DropChannels.html#braindecode.preprocessing.DropChannels)(ch_names[, on_missing])                                             | Braindecode preprocessor wrapper for [`drop_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.drop_channels).                                                                                |
| [`AddChannels`](generated/braindecode.preprocessing.AddChannels.html#braindecode.preprocessing.AddChannels)(add_list[, force_update_info])                                         | Braindecode preprocessor wrapper for [`add_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.add_channels).                                                                                  |
| [`CombineChannels`](generated/braindecode.preprocessing.CombineChannels.html#braindecode.preprocessing.CombineChannels)(groups[, method, keep_stim, ...])                          | Braindecode preprocessor wrapper for [`combine_channels()`](https://mne.tools/stable/generated/mne.channels.combine_channels.html#mne.channels.combine_channels).                                                     |
| [`RenameChannels`](generated/braindecode.preprocessing.RenameChannels.html#braindecode.preprocessing.RenameChannels)(mapping[, allow_duplicates, ...])                             | Braindecode preprocessor wrapper for [`rename_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.rename_channels).                                                                            |
| [`ReorderChannels`](generated/braindecode.preprocessing.ReorderChannels.html#braindecode.preprocessing.ReorderChannels)(ch_names)                                                  | Braindecode preprocessor wrapper for [`reorder_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.reorder_channels).                                                                          |
| [`SetChannelTypes`](generated/braindecode.preprocessing.SetChannelTypes.html#braindecode.preprocessing.SetChannelTypes)(mapping, \*[, ...])                                        | Braindecode preprocessor wrapper for [`set_channel_types()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.set_channel_types).                                                                        |
| [`InterpolateBads`](generated/braindecode.preprocessing.InterpolateBads.html#braindecode.preprocessing.InterpolateBads)([reset_bads, mode, origin, ...])                           | Braindecode preprocessor wrapper for [`interpolate_bads()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.interpolate_bads).                                                                          |
| [`InterpolateTo`](generated/braindecode.preprocessing.InterpolateTo.html#braindecode.preprocessing.InterpolateTo)(sensors[, origin, method, ...])                                  | Braindecode preprocessor wrapper for [`interpolate_to()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.interpolate_to).                                                                              |
| [`InterpolateBridgedElectrodes`](generated/braindecode.preprocessing.InterpolateBridgedElectrodes.html#braindecode.preprocessing.InterpolateBridgedElectrodes)(bridged_idx[, ...]) | Braindecode preprocessor wrapper for [`interpolate_bridged_electrodes()`](https://mne.tools/stable/generated/mne.preprocessing.interpolate_bridged_electrodes.html#mne.preprocessing.interpolate_bridged_electrodes). |
| [`ComputeBridgedElectrodes`](generated/braindecode.preprocessing.ComputeBridgedElectrodes.html#braindecode.preprocessing.ComputeBridgedElectrodes)([lm_cutoff, ...])               | Braindecode preprocessor wrapper for [`compute_bridged_electrodes()`](https://mne.tools/stable/generated/mne.preprocessing.compute_bridged_electrodes.html#mne.preprocessing.compute_bridged_electrodes).             |
| [`EqualizeChannels`](generated/braindecode.preprocessing.EqualizeChannels.html#braindecode.preprocessing.EqualizeChannels)([copy, verbose])                                        | Braindecode preprocessor wrapper for [`equalize_channels()`](https://mne.tools/stable/generated/mne.channels.equalize_channels.html#mne.channels.equalize_channels).                                                  |
| [`EqualizeBads`](generated/braindecode.preprocessing.EqualizeBads.html#braindecode.preprocessing.EqualizeBads)([interp_thresh, copy])                                              | Braindecode preprocessor wrapper for [`equalize_bads()`](https://mne.tools/stable/generated/mne.preprocessing.equalize_bads.html#mne.preprocessing.equalize_bads).                                                    |
| [`FindBadChannelsLof`](generated/braindecode.preprocessing.FindBadChannelsLof.html#braindecode.preprocessing.FindBadChannelsLof)([n_neighbors, picks, ...])                        | Braindecode preprocessor wrapper for [`find_bad_channels_lof()`](https://mne.tools/stable/generated/mne.preprocessing.find_bad_channels_lof.html#mne.preprocessing.find_bad_channels_lof).                            |

<a id="reference-montage"></a>

### Reference & Montage

| [`SetEEGReference`](generated/braindecode.preprocessing.SetEEGReference.html#braindecode.preprocessing.SetEEGReference)([ref_channels, copy, ...])           | Braindecode preprocessor wrapper for [`set_eeg_reference()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.set_eeg_reference).           |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`SetBipolarReference`](generated/braindecode.preprocessing.SetBipolarReference.html#braindecode.preprocessing.SetBipolarReference)(anode, cathode[, ...])   | Braindecode preprocessor wrapper for `set_bipolar_reference()`.                                                                                          |
| [`AddReferenceChannels`](generated/braindecode.preprocessing.AddReferenceChannels.html#braindecode.preprocessing.AddReferenceChannels)(ref_channels[, copy]) | Braindecode preprocessor wrapper for [`add_reference_channels()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.add_reference_channels). |
| [`SetMontage`](generated/braindecode.preprocessing.SetMontage.html#braindecode.preprocessing.SetMontage)(montage[, match_case, ...])                         | Braindecode preprocessor wrapper for [`set_montage()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.set_montage).                       |

<a id="ssp-projections"></a>

### SSP Projections

| [`AddProj`](generated/braindecode.preprocessing.AddProj.html#braindecode.preprocessing.AddProj)(projs[, remove_existing, verbose])   | Braindecode preprocessor wrapper for [`add_proj()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.add_proj).     |
|--------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| [`ApplyProj`](generated/braindecode.preprocessing.ApplyProj.html#braindecode.preprocessing.ApplyProj)(\*[, projs, verbose])          | Braindecode preprocessor wrapper for [`apply_proj()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.apply_proj). |
| [`DelProj`](generated/braindecode.preprocessing.DelProj.html#braindecode.preprocessing.DelProj)([idx])                               | Braindecode preprocessor wrapper for [`del_proj()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.del_proj).     |

<a id="data-transformation"></a>

### Data Transformation

| [`Crop`](generated/braindecode.preprocessing.Crop.html#braindecode.preprocessing.Crop)([tmin, tmax, include_tmax, ...])                                                    | Braindecode preprocessor wrapper for [`crop()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.crop).                                                                                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`CropByAnnotations`](generated/braindecode.preprocessing.CropByAnnotations.html#braindecode.preprocessing.CropByAnnotations)([annotations, verbose])                      | Braindecode preprocessor wrapper for [`crop_by_annotations()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.crop_by_annotations).                                                                    |
| [`ComputeCurrentSourceDensity`](generated/braindecode.preprocessing.ComputeCurrentSourceDensity.html#braindecode.preprocessing.ComputeCurrentSourceDensity)([sphere, ...]) | Braindecode preprocessor wrapper for [`compute_current_source_density()`](https://mne.tools/stable/generated/mne.preprocessing.compute_current_source_density.html#mne.preprocessing.compute_current_source_density). |
| [`FixStimArtifact`](generated/braindecode.preprocessing.FixStimArtifact.html#braindecode.preprocessing.FixStimArtifact)([events, event_id, tmin, ...])                     | Braindecode preprocessor wrapper for [`fix_stim_artifact()`](https://mne.tools/stable/generated/mne.preprocessing.fix_stim_artifact.html#mne.preprocessing.fix_stim_artifact).                                        |
| [`MaxwellFilter`](generated/braindecode.preprocessing.MaxwellFilter.html#braindecode.preprocessing.MaxwellFilter)([origin, int_order, ...])                                | Braindecode preprocessor wrapper for [`maxwell_filter()`](https://mne.tools/stable/generated/mne.preprocessing.maxwell_filter.html#mne.preprocessing.maxwell_filter).                                                 |
| [`RealignRaw`](generated/braindecode.preprocessing.RealignRaw.html#braindecode.preprocessing.RealignRaw)(other, t_raw, t_other, \*[, verbose])                             | Braindecode preprocessor wrapper for [`realign_raw()`](https://mne.tools/stable/generated/mne.preprocessing.realign_raw.html#mne.preprocessing.realign_raw).                                                          |
| [`RegressArtifact`](generated/braindecode.preprocessing.RegressArtifact.html#braindecode.preprocessing.RegressArtifact)([picks, exclude, ...])                             | Braindecode preprocessor wrapper for [`regress_artifact()`](https://mne.tools/stable/generated/mne.preprocessing.regress_artifact.html#mne.preprocessing.regress_artifact).                                           |

<a id="artifact-detection-annotation"></a>

### Artifact Detection & Annotation

| [`AnnotateAmplitude`](generated/braindecode.preprocessing.AnnotateAmplitude.html#braindecode.preprocessing.AnnotateAmplitude)([peak, flat, bad_percent, ...])     | Braindecode preprocessor wrapper for [`annotate_amplitude()`](https://mne.tools/stable/generated/mne.preprocessing.annotate_amplitude.html#mne.preprocessing.annotate_amplitude).             |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`AnnotateBreak`](generated/braindecode.preprocessing.AnnotateBreak.html#braindecode.preprocessing.AnnotateBreak)([events, min_break_duration, ...])              | Braindecode preprocessor wrapper for [`annotate_break()`](https://mne.tools/stable/generated/mne.preprocessing.annotate_break.html#mne.preprocessing.annotate_break).                         |
| [`AnnotateMovement`](generated/braindecode.preprocessing.AnnotateMovement.html#braindecode.preprocessing.AnnotateMovement)(pos[, ...])                            | Braindecode preprocessor wrapper for [`annotate_movement()`](https://mne.tools/stable/generated/mne.preprocessing.annotate_movement.html#mne.preprocessing.annotate_movement).                |
| [`AnnotateMuscleZscore`](generated/braindecode.preprocessing.AnnotateMuscleZscore.html#braindecode.preprocessing.AnnotateMuscleZscore)([threshold, ch_type, ...]) | Braindecode preprocessor wrapper for [`annotate_muscle_zscore()`](https://mne.tools/stable/generated/mne.preprocessing.annotate_muscle_zscore.html#mne.preprocessing.annotate_muscle_zscore). |
| [`AnnotateNan`](generated/braindecode.preprocessing.AnnotateNan.html#braindecode.preprocessing.AnnotateNan)(\*[, verbose])                                        | Braindecode preprocessor wrapper for [`annotate_nan()`](https://mne.tools/stable/generated/mne.preprocessing.annotate_nan.html#mne.preprocessing.annotate_nan).                               |

<a id="metadata-configuration"></a>

### Metadata & Configuration

| [`Anonymize`](generated/braindecode.preprocessing.Anonymize.html#braindecode.preprocessing.Anonymize)([daysback, keep_his, verbose])                                    | Braindecode preprocessor wrapper for [`anonymize()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.anonymize).                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`SetAnnotations`](generated/braindecode.preprocessing.SetAnnotations.html#braindecode.preprocessing.SetAnnotations)(annotations[, emit_warning, ...])                  | Braindecode preprocessor wrapper for [`set_annotations()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.set_annotations).                         |
| [`SetMeasDate`](generated/braindecode.preprocessing.SetMeasDate.html#braindecode.preprocessing.SetMeasDate)(meas_date)                                                  | Braindecode preprocessor wrapper for [`set_meas_date()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.set_meas_date).                             |
| [`AddEvents`](generated/braindecode.preprocessing.AddEvents.html#braindecode.preprocessing.AddEvents)(events[, stim_channel, replace])                                  | Braindecode preprocessor wrapper for [`add_events()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.add_events).                                   |
| [`FixMagCoilTypes`](generated/braindecode.preprocessing.FixMagCoilTypes.html#braindecode.preprocessing.FixMagCoilTypes)()                                               | Braindecode preprocessor wrapper for [`fix_mag_coil_types()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.fix_mag_coil_types).                   |
| [`ApplyGradientCompensation`](generated/braindecode.preprocessing.ApplyGradientCompensation.html#braindecode.preprocessing.ApplyGradientCompensation)(grade[, verbose]) | Braindecode preprocessor wrapper for [`apply_gradient_compensation()`](https://mne.tools/stable/generated/mne.io.Raw.html#mne.io.Raw.apply_gradient_compensation). |

<a id="data-utils"></a>

## Data Utils

`braindecode.datautil`:

| [`save_concat_dataset`](generated/braindecode.datautil.save_concat_dataset.html#braindecode.datautil.save_concat_dataset)(path, concat_dataset[, ...])   |                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| [`load_concat_dataset`](generated/braindecode.datautil.load_concat_dataset.html#braindecode.datautil.load_concat_dataset)(path, preload[, ...])          | Load a stored BaseConcatDataset from.   |
| [`infer_signal_properties`](generated/braindecode.datautil.infer_signal_properties.html#braindecode.datautil.infer_signal_properties)(X[, y, mode, ...]) | Infers signal properties from the data. |

<a id="samplers"></a>

## Samplers

Samplers that can used to sample EEG data for training and testing and to create batches
of data, used on Self’Supervised Learning and other tasks.

`braindecode.samplers`:

| [`GroupedBatchSampler`](generated/braindecode.samplers.GroupedBatchSampler.html#braindecode.samplers.GroupedBatchSampler)(groups, batch_sizes, \*)                                          | Yield shuffled batches of dataset indices sharing a metadata value.                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`RecordingSampler`](generated/braindecode.samplers.RecordingSampler.html#braindecode.samplers.RecordingSampler)(metadata[, random_state])                                                  | Base sampler simplifying sampling from recordings.                                                                                                                                                               |
| [`DistributedRecordingSampler`](generated/braindecode.samplers.DistributedRecordingSampler.html#braindecode.samplers.DistributedRecordingSampler)(metadata[, ...])                          | Base sampler simplifying sampling from recordings in distributed setting.                                                                                                                                        |
| [`SequenceSampler`](generated/braindecode.samplers.SequenceSampler.html#braindecode.samplers.SequenceSampler)(metadata, n_windows, ...[, ...])                                              | Sample sequences of consecutive windows.                                                                                                                                                                         |
| [`RelativePositioningSampler`](generated/braindecode.samplers.RelativePositioningSampler.html#braindecode.samplers.RelativePositioningSampler)(metadata, ...[, ...])                        | Sample examples for the relative positioning task from [[R0467437a2408-Banville2020]](generated/braindecode.samplers.RelativePositioningSampler.html#r0467437a2408-banville2020).                                |
| [`DistributedRelativePositioningSampler`](generated/braindecode.samplers.DistributedRelativePositioningSampler.html#braindecode.samplers.DistributedRelativePositioningSampler)(...[, ...]) | Sample examples for the relative positioning task from [[Rc4a232d8b33d-Banville2020]](generated/braindecode.samplers.DistributedRelativePositioningSampler.html#rc4a232d8b33d-banville2020) in distributed mode. |
| [`BalancedSequenceSampler`](generated/braindecode.samplers.BalancedSequenceSampler.html#braindecode.samplers.BalancedSequenceSampler)(metadata, n_windows)                                  | Balanced sampling of sequences of consecutive windows with categorical targets.                                                                                                                                  |

<a id="augmentation-api"></a>

<a id="augmentation"></a>

## Augmentation

The augmentation module follow the pytorch transforms API. It contains transformations
that can be applied to EEG data. The transformations can be used to augment the data
during training, which can help improve the performance of the model. The
transformations can be applied to the data in a variety of ways, including time’domain
transformations, frequency’domain transformations, and spatial transformations.

`braindecode.augmentation`:

| [`Transform`](generated/braindecode.augmentation.Transform.html#braindecode.augmentation.Transform)([probability, random_state])                                           | Basic transform class used for implementing data augmentation.                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`IdentityTransform`](generated/braindecode.augmentation.IdentityTransform.html#braindecode.augmentation.IdentityTransform)([probability, random_state])                   | Identity transform.                                                                                                                                                    |
| [`Compose`](generated/braindecode.augmentation.Compose.html#braindecode.augmentation.Compose)(transforms)                                                                  | Transform composition.                                                                                                                                                 |
| [`AugmentedDataLoader`](generated/braindecode.augmentation.AugmentedDataLoader.html#braindecode.augmentation.AugmentedDataLoader)(dataset[, transforms, ...])              | A base dataloader class customized to applying augmentation Transforms.                                                                                                |
| [`TimeReverse`](generated/braindecode.augmentation.TimeReverse.html#braindecode.augmentation.TimeReverse)(probability[, random_state])                                     | Flip the time axis of each input with a given probability.                                                                                                             |
| [`SignFlip`](generated/braindecode.augmentation.SignFlip.html#braindecode.augmentation.SignFlip)(probability[, random_state])                                              | Flip the sign axis of each input with a given probability.                                                                                                             |
| [`FTSurrogate`](generated/braindecode.augmentation.FTSurrogate.html#braindecode.augmentation.FTSurrogate)(probability[, ...])                                              | FT surrogate augmentation of a single EEG channel, as proposed in [[Ra7c6c14d9bd9-1]](generated/braindecode.augmentation.FTSurrogate.html#ra7c6c14d9bd9-1).            |
| [`ChannelsShuffle`](generated/braindecode.augmentation.ChannelsShuffle.html#braindecode.augmentation.ChannelsShuffle)(probability[, p_shuffle, ...])                       | Randomly shuffle channels in EEG data matrix.                                                                                                                          |
| [`ChannelsDropout`](generated/braindecode.augmentation.ChannelsDropout.html#braindecode.augmentation.ChannelsDropout)(probability[, p_drop, ...])                          | Randomly set channels to flat signal.                                                                                                                                  |
| [`GaussianNoise`](generated/braindecode.augmentation.GaussianNoise.html#braindecode.augmentation.GaussianNoise)(probability[, std, random_state])                          | Randomly add white noise to all channels.                                                                                                                              |
| [`ChannelsSymmetry`](generated/braindecode.augmentation.ChannelsSymmetry.html#braindecode.augmentation.ChannelsSymmetry)(probability, ordered_ch_names)                    | Permute EEG channels inverting left and right-side sensors.                                                                                                            |
| [`SmoothTimeMask`](generated/braindecode.augmentation.SmoothTimeMask.html#braindecode.augmentation.SmoothTimeMask)(probability[, ...])                                     | Smoothly replace a randomly chosen contiguous part of all channels by.                                                                                                 |
| [`BandstopFilter`](generated/braindecode.augmentation.BandstopFilter.html#braindecode.augmentation.BandstopFilter)(probability, sfreq[, ...])                              | Apply a band-stop filter with desired bandwidth at a randomly selected.                                                                                                |
| [`FrequencyShift`](generated/braindecode.augmentation.FrequencyShift.html#braindecode.augmentation.FrequencyShift)(probability, sfreq[, ...])                              | Add a random shift in the frequency domain to all channels.                                                                                                            |
| [`SensorsRotation`](generated/braindecode.augmentation.SensorsRotation.html#braindecode.augmentation.SensorsRotation)(probability, ...[, axis, ...])                       | Interpolates EEG signals over sensors rotated around the desired axis.                                                                                                 |
| [`SensorsZRotation`](generated/braindecode.augmentation.SensorsZRotation.html#braindecode.augmentation.SensorsZRotation)(probability, ordered_ch_names)                    | Interpolates EEG signals over sensors rotated around the Z axis.                                                                                                       |
| [`SensorsYRotation`](generated/braindecode.augmentation.SensorsYRotation.html#braindecode.augmentation.SensorsYRotation)(probability, ordered_ch_names)                    | Interpolates EEG signals over sensors rotated around the Y axis.                                                                                                       |
| [`SensorsXRotation`](generated/braindecode.augmentation.SensorsXRotation.html#braindecode.augmentation.SensorsXRotation)(probability, ordered_ch_names)                    | Interpolates EEG signals over sensors rotated around the X axis.                                                                                                       |
| [`Mixup`](generated/braindecode.augmentation.Mixup.html#braindecode.augmentation.Mixup)(alpha[, beta_per_sample, random_state])                                            | Implements Iterator for Mixup for EEG data.                                                                                                                            |
| [`CutMix`](generated/braindecode.augmentation.CutMix.html#braindecode.augmentation.CutMix)(alpha[, beta_per_sample, random_state])                                         | Implements CutMix for EEG data.                                                                                                                                        |
| [`LabelSmoothing`](generated/braindecode.augmentation.LabelSmoothing.html#braindecode.augmentation.LabelSmoothing)(epsilon[, num_classes, ...])                            | Label smoothing from Szegedy et al. (2016) [[Ra94099d9f2c3-1]](generated/braindecode.augmentation.LabelSmoothing.html#ra94099d9f2c3-1).                                |
| [`SegmentationReconstruction`](generated/braindecode.augmentation.SegmentationReconstruction.html#braindecode.augmentation.SegmentationReconstruction)(probability[, ...]) | Segmentation Reconstruction from Lotte (2015) [[R78e7a66c7d6f-Lotte2015]](generated/braindecode.augmentation.SegmentationReconstruction.html#r78e7a66c7d6f-lotte2015). |
| [`MaskEncoding`](generated/braindecode.augmentation.MaskEncoding.html#braindecode.augmentation.MaskEncoding)(probability[, max_mask_ratio, ...])                           | MaskEncoding from [[R9102599ed233-1]](generated/braindecode.augmentation.MaskEncoding.html#r9102599ed233-1).                                                           |
| [`AmplitudeScale`](generated/braindecode.augmentation.AmplitudeScale.html#braindecode.augmentation.AmplitudeScale)(probability[, interval, ...])                           | Rescale amplitude based on a random sampled scaling value.                                                                                                             |
| [`BandRotation`](generated/braindecode.augmentation.BandRotation.html#braindecode.augmentation.BandRotation)(probability[, num_bands, ...])                                | Per-band electrode rotation + inter-band temporal jitter.                                                                                                              |
| [`ChannelsReref`](generated/braindecode.augmentation.ChannelsReref.html#braindecode.augmentation.ChannelsReref)(probability[, random_state])                               | Randomly re-reference channels in EEG data matrix.                                                                                                                     |
| [`TrivialAugment`](generated/braindecode.augmentation.TrivialAugment.html#braindecode.augmentation.TrivialAugment)([probability, sfreq, ...])                              | Apply one randomly sampled label-preserving augmentation per example.                                                                                                  |

The functional augmentation API contains the same transformations as the transforms API,
but they are implemented as functions.

`braindecode.augmentation.functional`:

| [`identity`](generated/braindecode.augmentation.functional.identity.html#braindecode.augmentation.functional.identity)(X, y)                                                               | Identity operation.                                                                                                                                                     |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`time_reverse`](generated/braindecode.augmentation.functional.time_reverse.html#braindecode.augmentation.functional.time_reverse)(X, y)                                                   | Flip the time axis of each input.                                                                                                                                       |
| [`sign_flip`](generated/braindecode.augmentation.functional.sign_flip.html#braindecode.augmentation.functional.sign_flip)(X, y)                                                            | Flip the sign axis of each input.                                                                                                                                       |
| [`ft_surrogate`](generated/braindecode.augmentation.functional.ft_surrogate.html#braindecode.augmentation.functional.ft_surrogate)(X, y, phase_noise_magnitude, ...)                       | FT surrogate augmentation of a single EEG channel, as proposed in [[R52a4658fffa7-1]](generated/braindecode.augmentation.functional.ft_surrogate.html#r52a4658fffa7-1). |
| [`channels_dropout`](generated/braindecode.augmentation.functional.channels_dropout.html#braindecode.augmentation.functional.channels_dropout)(X, y, p_drop[, random_state])               | Randomly set channels to flat signal.                                                                                                                                   |
| [`channels_shuffle`](generated/braindecode.augmentation.functional.channels_shuffle.html#braindecode.augmentation.functional.channels_shuffle)(X, y, p_shuffle[, random_state])            | Randomly shuffle channels in EEG data matrix.                                                                                                                           |
| [`channels_permute`](generated/braindecode.augmentation.functional.channels_permute.html#braindecode.augmentation.functional.channels_permute)(X, y, permutation)                          | Permute EEG channels according to fixed permutation matrix.                                                                                                             |
| [`gaussian_noise`](generated/braindecode.augmentation.functional.gaussian_noise.html#braindecode.augmentation.functional.gaussian_noise)(X, y, std[, random_state])                        | Randomly add white Gaussian noise to all channels.                                                                                                                      |
| [`smooth_time_mask`](generated/braindecode.augmentation.functional.smooth_time_mask.html#braindecode.augmentation.functional.smooth_time_mask)(X, y, ...)                                  | Smoothly replace a contiguous part of all channels by zeros.                                                                                                            |
| [`bandstop_filter`](generated/braindecode.augmentation.functional.bandstop_filter.html#braindecode.augmentation.functional.bandstop_filter)(X, y, sfreq, bandwidth, ...)                   | Apply a band-stop filter with desired bandwidth at the desired frequency.                                                                                               |
| [`frequency_shift`](generated/braindecode.augmentation.functional.frequency_shift.html#braindecode.augmentation.functional.frequency_shift)(X, y, delta_freq, sfreq)                       | Adds a shift in the frequency domain to all channels.                                                                                                                   |
| [`sensors_rotation`](generated/braindecode.augmentation.functional.sensors_rotation.html#braindecode.augmentation.functional.sensors_rotation)(X, y, ...)                                  | Interpolates EEG signals over sensors rotated around the desired axis.                                                                                                  |
| [`mixup`](generated/braindecode.augmentation.functional.mixup.html#braindecode.augmentation.functional.mixup)(X, y, lam, idx_perm)                                                         | Mixes two channels of EEG data.                                                                                                                                         |
| [`cutmix`](generated/braindecode.augmentation.functional.cutmix.html#braindecode.augmentation.functional.cutmix)(X, y, idx_perm, cut_t_start, cut_t_len)                                   | Paste a time region of shuffled examples into the original examples.                                                                                                    |
| [`label_smoothing`](generated/braindecode.augmentation.functional.label_smoothing.html#braindecode.augmentation.functional.label_smoothing)(X, y, epsilon[, num_classes])                  | Smooth targets toward the uniform distribution over the classes.                                                                                                        |
| [`segmentation_reconstruction`](generated/braindecode.augmentation.functional.segmentation_reconstruction.html#braindecode.augmentation.functional.segmentation_reconstruction)(X, y, ...) | Segment and reconstruct EEG data from [[Rc19448ba78ac-1]](generated/braindecode.augmentation.functional.segmentation_reconstruction.html#rc19448ba78ac-1).              |
| [`mask_encoding`](generated/braindecode.augmentation.functional.mask_encoding.html#braindecode.augmentation.functional.mask_encoding)(X, y, time_start, ...)                               | Mark encoding from Ding et al (2024) from [[Re49696d5b28b-ding2024]](generated/braindecode.augmentation.functional.mask_encoding.html#re49696d5b28b-ding2024).          |
| [`amplitude_scale`](generated/braindecode.augmentation.functional.amplitude_scale.html#braindecode.augmentation.functional.amplitude_scale)(X, y, scale[, random_state])                   | Rescale amplitude of each channel based on a random sampled scaling value.                                                                                              |
| [`channels_rereference`](generated/braindecode.augmentation.functional.channels_rereference.html#braindecode.augmentation.functional.channels_rereference)(X, y[, random_state])           | Randomly re-reference channels in EEG data matrix.                                                                                                                      |

<a id="classifier"></a>

## Classifier

Skorch wrapper for braindecode models. The skorch wrapper allows to use braindecode
models with scikit’learn API.

`braindecode.classifier`:

| [`EEGClassifier`](generated/braindecode.classifier.EEGClassifier.html#braindecode.classifier.EEGClassifier)(module, \*args[, criterion, ...])   | Classifier that does not assume softmax activation.   |
|-------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|

<a id="regressor"></a>

## Regressor

Skorch wrapper for braindecode models focus on regression tasks. The skorch wrapper
allows to use braindecode models with scikit’learn API.

`braindecode.regressor`:

| [`EEGRegressor`](generated/braindecode.regressor.EEGRegressor.html#braindecode.regressor.EEGRegressor)(module, \*args[, cropped, ...])   | Regressor that calls loss function directly.   |
|------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|

<a id="training"></a>

## Training

Training module contains functions and classes for training and evaluating EEG models.
It is inside the Classifier and Regressor skorch classes, and it is used to train the
models and evaluate their performance.

`braindecode.training`:

| [`CroppedLoss`](generated/braindecode.training.CroppedLoss.html#braindecode.training.CroppedLoss)(loss_function)                                                         | Compute Loss after averaging predictions across time.                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`TimeSeriesLoss`](generated/braindecode.training.TimeSeriesLoss.html#braindecode.training.TimeSeriesLoss)(loss_function)                                                | Compute Loss between timeseries targets and predictions.                                                                                                                     |
| [`DanceLoss`](generated/braindecode.training.DanceLoss.html#braindecode.training.DanceLoss)([weight_class, weight_iou, ...])                                             | DANCE criterion: matched DETR (CE + IoU) + dense CE + consistency KL.                                                                                                        |
| [`info_nce`](generated/braindecode.training.info_nce.html#braindecode.training.info_nce)(z1, z2[, temperature])                                                          | InfoNCE (NT-Xent) contrastive loss between two views of a batch [[R90494a613b32-1]](generated/braindecode.training.info_nce.html#r90494a613b32-1).                           |
| [`CroppedTrialEpochScoring`](generated/braindecode.training.CroppedTrialEpochScoring.html#braindecode.training.CroppedTrialEpochScoring)(scoring[, ...])                 | Class to compute scores for trials from a model that predicts (super)crops.                                                                                                  |
| [`CroppedTimeSeriesEpochScoring`](generated/braindecode.training.CroppedTimeSeriesEpochScoring.html#braindecode.training.CroppedTimeSeriesEpochScoring)(scoring[, ...])  | Class to compute scores for trials from a model that predicts (super)crops with time series target.                                                                          |
| [`PostEpochTrainScoring`](generated/braindecode.training.PostEpochTrainScoring.html#braindecode.training.PostEpochTrainScoring)(scoring[, ...])                          | Epoch Scoring class that recomputes predictions after the epoch on the training in validation mode.                                                                          |
| [`mixup_criterion`](generated/braindecode.training.mixup_criterion.html#braindecode.training.mixup_criterion)(preds, target)                                             | Implements loss for Mixup for EEG data.                                                                                                                                      |
| [`trial_preds_from_window_preds`](generated/braindecode.training.trial_preds_from_window_preds.html#braindecode.training.trial_preds_from_window_preds)(preds, ...)      | Assigning window predictions to trials  while removing duplicate predictions.                                                                                                |
| [`predict_trials`](generated/braindecode.training.predict_trials.html#braindecode.training.predict_trials)(module, dataset[, ...])                                       | Create trialwise predictions and optionally also return trialwise targets from a cropped dataset given a module.                                                             |
| [`iter_trial_predictions`](generated/braindecode.training.iter_trial_predictions.html#braindecode.training.iter_trial_predictions)(module, dataset[, ...])               | Yield cropped predictions, or `(prediction, target)` pairs, trial by trial.                                                                                                  |
| [`iter_trial_prediction_chunks`](generated/braindecode.training.iter_trial_prediction_chunks.html#braindecode.training.iter_trial_prediction_chunks)(module, ...[, ...]) | Yield predictions in chunks of at most `windows_per_chunk` windows.                                                                                                          |
| [`TrialPredictionChunk`](generated/braindecode.training.TrialPredictionChunk.html#braindecode.training.TrialPredictionChunk)(trial_index, ...)                           | One chunk yielded by [`iter_trial_prediction_chunks()`](generated/braindecode.training.iter_trial_prediction_chunks.html#braindecode.training.iter_trial_prediction_chunks). |
| [`f1_event`](generated/braindecode.training.f1_event.html#braindecode.training.f1_event)(pred_events, gt_events[, iou_threshold])                                        | COCO-style greedy event F1: TP requires IoU > threshold AND class match.                                                                                                     |
| [`szcore_event_scores`](generated/braindecode.training.szcore_event_scores.html#braindecode.training.szcore_event_scores)(reference, hypothesis, ...)                    | SzCORE event-based seizure scoring of one recording.                                                                                                                         |

The section [Predict whole trials](auto_examples/model_building/plot_bcic_iv_2a_moabb_cropped.html#cropped-inference) of the cropped decoding tutorial runs the trial
functions on a trained model.

<a id="utils"></a>

## Utils

Functions available in braindecode util module.

`braindecode.util`:

| [`set_random_seeds`](generated/braindecode.util.set_random_seeds.html#braindecode.util.set_random_seeds)(seed, cuda[, cudnn_benchmark])   | Set seeds for python random module numpy.random and torch.       |
|-------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| [`resolve_montage_name`](generated/braindecode.util.resolve_montage_name.html#braindecode.util.resolve_montage_name)(name)                | Return the current MNE name for a standard montage.              |
| [`channel_type_of`](generated/braindecode.util.channel_type_of.html#braindecode.util.channel_type_of)(ch)                                 | Channel type of one `chs_info` dict, whichever dialect wrote it. |

<a id="visualization"></a>

## Visualization

Tools for opening up trained EEG decoders: per-trial attribution maps, sanity-check
protocols that probe whether those maps reflect what the model actually learned,
attribution-quality metrics, topographic projection, and confusion-matrix plotting.

The end-to-end workflow tracks the EEG-XAI benchmark of Sujatha Ravindran &
Contreras-Vidal (Sci Rep 2023, DOI [10.1038/s41598-023-43871-8](https://pmc.ncbi.nlm.nih.gov/articles/PMC10584975/)): compute attributions, randomize
labels and weights, score the resulting maps against the trained-model reference, and
decide which methods are trustworthy on your data. See the [interpretability
tutorial](auto_examples/advanced_training/plot_interpretability.html#interpretability-tutorial) for a worked example on BCI IV 2a.

`braindecode.visualization`:

<a id="time-domain-attribution"></a>

### Time-domain attribution

These [Captum](https://captum.ai/) wrappers compute one attribution map per trial.
Install the optional dependency with `pip install braindecode[viz]`. Input-space
methods return a tensor with the spatial shape of `x`. [`layer_grad_cam()`](generated/braindecode.visualization.layer_grad_cam.html#braindecode.visualization.layer_grad_cam) returns
`(batch, n_times)` for a layer with one spatial axis, such as a one-dimensional
convolution, and `(batch, n_chans, n_times)` for a layer with two; see its docstring
for the axis order this assumes.

| [`saliency`](generated/braindecode.visualization.saliency.html#braindecode.visualization.saliency)(model, x, target)                                            | Vanilla saliency: `|d y[target] / d x|`.                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [`input_x_gradient`](generated/braindecode.visualization.input_x_gradient.html#braindecode.visualization.input_x_gradient)(model, x, target)                    | Element-wise input × input-gradient.                                 |
| [`integrated_gradients`](generated/braindecode.visualization.integrated_gradients.html#braindecode.visualization.integrated_gradients)(model, x, target[, ...]) | Integrated Gradients (Sundararajan et al., 2017) via captum.         |
| [`layer_grad_cam`](generated/braindecode.visualization.layer_grad_cam.html#braindecode.visualization.layer_grad_cam)(model, x, target, layer)                   | Compute a class activation map at a convolutional layer with Captum. |
| [`guided_backprop`](generated/braindecode.visualization.guided_backprop.html#braindecode.visualization.guided_backprop)(model, x, target)                       | GuidedBackprop attribution (Springenberg et al., 2014) via captum.   |
| [`deconvolution`](generated/braindecode.visualization.deconvolution.html#braindecode.visualization.deconvolution)(model, x, target)                             | DeconvNet-style attribution (Zeiler & Fergus, 2014) via captum.      |
| [`deep_lift`](generated/braindecode.visualization.deep_lift.html#braindecode.visualization.deep_lift)(model, x, target[, baseline])                             | DeepLIFT attribution (Shrikumar et al., 2017) via captum.            |
| [`lrp`](generated/braindecode.visualization.lrp.html#braindecode.visualization.lrp)(model, x, target)                                                           | Layer-wise Relevance Propagation (Bach et al., 2015) via captum.     |

<a id="frequency-domain-attribution"></a>

### Frequency-domain attribution

Gradient of each model output with respect to the **amplitude spectrum** of the input —
a complement to the time-domain methods that makes oscillatory contributions (e.g.
alpha/beta motor imagery) visible directly in the topomap. Implemented in pure PyTorch
via `rfft`/`irfft` round-tripping; no captum needed.

| [`amplitude_gradients`](generated/braindecode.visualization.amplitude_gradients.html#braindecode.visualization.amplitude_gradients)(model, x)                                 | Per-batch amplitude gradients.                                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`amplitude_gradients_per_trial`](generated/braindecode.visualization.amplitude_gradients_per_trial.html#braindecode.visualization.amplitude_gradients_per_trial)(model, ...) | Concatenated [`amplitude_gradients()`](generated/braindecode.visualization.amplitude_gradients.html#braindecode.visualization.amplitude_gradients) over every trial in a dataset. |

<a id="sanity-check-protocols"></a>

### Sanity-check protocols

Adebayo et al. (NeurIPS 2018) randomization checks for attribution maps, reused on EEG
decoders by Sujatha Ravindran & Contreras-Vidal. [`random_target()`](generated/braindecode.visualization.random_target.html#braindecode.visualization.random_target) powers the
**label-randomization** check (does the map change when you ask about the wrong class?)
and [`cascading_layer_reset()`](generated/braindecode.visualization.cascading_layer_reset.html#braindecode.visualization.cascading_layer_reset) powers the **weight-randomization** check (does the
map collapse as the trained weights are progressively replaced?). An attribution method
that survives both is suspicious — its output likely reflects architecture rather than
learning.

| [`random_target`](generated/braindecode.visualization.random_target.html#braindecode.visualization.random_target)(target, n_classes[, generator])                  | Return labels uniformly sampled from `{0, ..., n_classes-1} \ target`.   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| [`cascading_layer_reset`](generated/braindecode.visualization.cascading_layer_reset.html#braindecode.visualization.cascading_layer_reset)(model[, deepcopy_first]) | Yield the working model after each successive layer reset.               |

<a id="attribution-quality-metrics"></a>

### Attribution-quality metrics

Score how similar two attribution maps are: typically a trained-model attribution
against a randomized-model attribution, or against a ground-truth mask from a simulator.
[`compute_metrics()`](generated/braindecode.visualization.compute_metrics.html#braindecode.visualization.compute_metrics) returns twelve cosine / Pearson / mass-accuracy / rank-accuracy
variants; [`compute_ssim_metrics()`](generated/braindecode.visualization.compute_ssim_metrics.html#braindecode.visualization.compute_ssim_metrics) adds four SSIM-based scores using a pure-torch
reimplementation of skimage’s structural similarity (no extra dependency). Pass
`chs_info=` to score topographic projections instead of raw attribution maps.

| [`compute_metrics`](generated/braindecode.visualization.compute_metrics.html#braindecode.visualization.compute_metrics)(explanations, reference[, ...])         | Compute attribution-quality metrics between explanations and reference.   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| [`compute_ssim_metrics`](generated/braindecode.visualization.compute_ssim_metrics.html#braindecode.visualization.compute_ssim_metrics)(explanations, reference) | Compute four SSIM-based attribution-quality metrics.                      |
| [`METRIC_NAMES`](generated/braindecode.visualization.METRIC_NAMES.html#braindecode.visualization.METRIC_NAMES)                                                  | Built-in mutable sequence.                                                |
| [`SSIM_METRIC_NAMES`](generated/braindecode.visualization.SSIM_METRIC_NAMES.html#braindecode.visualization.SSIM_METRIC_NAMES)                                   | Built-in mutable sequence.                                                |

<a id="activations"></a>

### Activations

Read or replace a submodule’s output during a forward pass. The temporary hooks are
removed even when the forward pass raises.

| [`capture_activations`](generated/braindecode.visualization.capture_activations.html#braindecode.visualization.capture_activations)(model, x, layer)                                      | Return the output emitted by `layer` during `model(x)`.   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| [`run_with_activation_substitution`](generated/braindecode.visualization.run_with_activation_substitution.html#braindecode.visualization.run_with_activation_substitution)(model, x, ...) | Run `model(x)` after replacing `layer`'s output.          |

<a id="topography"></a>

### Topography

Project per-channel scalar values onto a 2-D scalp topomap grid via Clough-Tocher
triangulation on MNE-derived sensor coordinates. Returns a plain `ndarray` so callers
can compose with their own plotting stack rather than going through
[`mne.viz.plot_topomap()`](https://mne.tools/stable/generated/mne.viz.plot_topomap.html#mne.viz.plot_topomap) (and its matplotlib roundtrip).

| [`project_to_topomap`](generated/braindecode.visualization.project_to_topomap.html#braindecode.visualization.project_to_topomap)(data, chs_info[, res])   | Project per-channel attribution values onto a 2-D scalp topomap grid.   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|

<a id="plotting"></a>

### Plotting

| [`plot_confusion_matrix`](generated/braindecode.visualization.plot_confusion_matrix.html#braindecode.visualization.plot_confusion_matrix)(confusion_mat[, ...])   | Generates a confusion matrix with additional precision and sensitivity metrics as in [[R8046536b33dd-1]](generated/braindecode.visualization.plot_confusion_matrix.html#r8046536b33dd-1).   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
