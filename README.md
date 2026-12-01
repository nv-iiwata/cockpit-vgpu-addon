# NVIDIA vGPU Management for Cockpit on RHEL and Ubuntu KVM

## Overview / 概要

On Red Hat Enterprise Linux (RHEL) KVM and Ubuntu KVM, manually configuring NVIDIA vGPU with vendor-specific VFIO involves several command-line steps. Administrators inspect the GPU's physical function (PF) and SR-IOV virtual functions (VFs), set a vGPU profile on a VF, and assign that VF to a virtual machine (VM) through libvirt. The VM's PCI device entry must specify `managed='no'`. A host reboot disables the VFs, so the host also needs a startup procedure to re-enable them and restore the vGPU configuration. [NVIDIA vGPU Configuration Guide](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-user-guide/installing-configuring-grid-vgpu.html)

Red Hat documents Cockpit as a way to manage KVM VMs from a browser. This add-on brings vGPU configuration into the same interface on RHEL and Ubuntu. After installation, administrators can inspect PFs and VFs, configure profiles, assign vGPUs to stopped VMs, and choose which settings to restore at startup, all from Cockpit. The add-on sets `managed='no'` during assignment, and its startup service re-enables the VFs and reapplies the saved host configuration. [Red Hat web console documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_systems_in_the_rhel_web_console/installing-web-console-add-ons-and-creating-custom-pages)

Red Hat Enterprise Linux（RHEL）KVM と Ubuntu KVM で、NVIDIA のベンダー固有 VFIO を使って vGPU を手動構成するには、複数のコマンドライン操作が必要です。GPU の物理機能（PF）と SR-IOV 仮想機能（VF）の状態を確認し、VF に vGPU プロファイルを設定して、libvirt で仮想マシン（VM）に割り当てます。その際、VM の PCI デバイス定義に `managed='no'` を指定する必要があります。VF はホストの再起動で無効になるため、同じ構成を使い続けるには、起動時に VF を再有効化し、vGPU 設定を復元する仕組みも必要です。 [NVIDIA vGPU 構成ガイド](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-user-guide/installing-configuring-grid-vgpu.html)

Red Hat が KVM の VM をブラウザーから管理する方法として案内している Cockpit に、RHEL と Ubuntu 向けの vGPU 管理画面を追加しました。導入後は、PF／VF の確認、プロファイルの設定、停止中の VM への割り当て、起動時に復元する項目の選択まで、コマンドを入力せずに Cockpit から行えます。VM への割り当て時にはアドオンが `managed='no'` を設定し、ホストの起動時には復元サービスが VF を再有効化して保存済みの構成を適用します。 [Red Hat の Web コンソールドキュメント](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_systems_in_the_rhel_web_console/installing-web-console-add-ons-and-creating-custom-pages)

## Prerequisites / 前提条件

Complete the following setup before installing the add-on.

- Configure KVM and libvirt on the target host.
- Install and configure a compatible NVIDIA vGPU Manager on the host.
- Create the VMs that will use vGPUs.
- Install and configure Cockpit on the host, and verify that you can sign in.

アドオンを導入する前に、以下の準備を済ませてください。

- 対象ホストで KVM と libvirt を構成済みであること。
- ホストに対応する NVIDIA vGPU Manager を導入・構成済みであること。
- vGPU を割り当てる VM を作成済みであること。
- ホストで Cockpit を導入・構成済みで、ログインできること。

## Downloads / ダウンロード

Choose the package for your KVM host and preferred language. Each ZIP includes its installation guide.

KVM ホストの OS と利用する言語に合わせて ZIP を選択してください。各 ZIP に導入手順を同梱しています。

| KVM host / ホスト | Language / 言語 | Add-on ZIP / 配布パッケージ | Installation guide / 導入手順 |
| --- | --- | --- | --- |
| RHEL KVM | 日本語 | [Download ZIP](dist/vgpu-cockpit-ui-rhel-kvm-ja-v1.zip?raw=true) | [導入・更新手順](docs/INSTALL.ja.md) |
| RHEL KVM | English | [Download ZIP](dist/vgpu-cockpit-ui-rhel-kvm-en-v1.zip?raw=true) | [Install and upgrade](docs/INSTALL.en.md) |
| Ubuntu 26.04 LTS KVM | 日本語 | [Download ZIP](dist/vgpu-cockpit-ui-ubuntu-kvm-ja-v1.zip?raw=true) | [導入・更新手順](docs/INSTALL.ubuntu-26.04.ja.md) |
| Ubuntu 26.04 LTS KVM | English | [Download ZIP](dist/vgpu-cockpit-ui-ubuntu-kvm-en-v1.zip?raw=true) | [Install and upgrade](docs/INSTALL.ubuntu-26.04.en.md) |

### Operation overview / 操作概要

- [日本語 PDF](docs/cockpit-vgpu-addon-operation-guide-ja.pdf)
- [English PDF](docs/cockpit-vgpu-addon-operation-guide-en.pdf)

## Supported vGPU modes

| Mode | What the add-on manages |
| --- | --- |
| **Equal-Size** | Time-sliced vGPUs with the same framebuffer size on a physical GPU. |
| **Mixed-Size** | Time-sliced vGPUs with different framebuffer sizes on a capable GPU, such as L40S. Cockpit shows the profiles the driver reports as available for the current configuration. |
| **MIG** | Graphics-capable GPU instances (`+gfx`) and their default compute instances on RTX PRO 6000 / 4500 Blackwell Server Edition. Create a GI and CI, then configure a MIG-backed vGPU on a VF and select the parent GI. |

The add-on configures SR-IOV VFs using NVIDIA vendor-specific VFIO. It hides the MIG option on GPUs such as L40S. Mixed-Size in this add-on applies to the physical GPU with MIG disabled. Check NVIDIA's platform-specific matrices for the GPU, host release, and mode combination. On Ubuntu 26.04, the vGPU 21.0 Mixed-Size table omits that host release for RTX PRO 6000 / 4500 Blackwell Server Edition and L40S. [RHEL KVM validated platforms](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-red-hat-el-kvm/validated-platforms.html) · [Ubuntu validated platforms](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-ubuntu/validated-platforms.html)

## vGPU scheduler

The **vGPU scheduler** tab shows the current policy for the selected GPU and the settings reported by the driver.

| Scheduler | How GPU time is shared |
| --- | --- |
| **Best Effort** | A vGPU can use GPU time that other vGPUs leave idle. |
| **Equal Share** | Running vGPUs share GPU time equally. Each share changes as vGPUs start or stop. |
| **Fixed Share** | Each vGPU receives a fixed share based on its vGPU type. |

- Enable **Administrative access**. Before changing the scheduler, shut down all VMs using the selected GPU and clear the vGPU profiles on all its VFs. Confirm **Active vGPUs** is zero.
- Select a policy, then choose **Validate proposed settings → Apply scheduler**. Equal Share and Fixed Share accept a scheduling frequency and averaging factor within the reported ranges. **Driver default** leaves the value to the driver. After applying, verify the policy under **Current scheduler**.
- This add-on applies changes to physical GPUs with MIG disabled. In MIG mode it displays the selected GI's current policy. Mixed-Size with Fixed Share is unavailable in this build.
- Scheduler changes are temporary. A host reboot, driver reload, or VF enablement clears them. The **Startup restore** tab does not reapply the scheduler.

[NVIDIA vGPU scheduling guide](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-user-guide/changing-vgpu-scheduling-policy.html)

## Features

- Select a physical GPU to inspect its active mode, PCI addresses, SR-IOV VFs, available profiles, and VM references. Cockpit uses the host's existing sign-in and TLS configuration.
- Use **Administrative access** to apply a mode change, enable VFs, configure or clear a vGPU type, and attach to a stopped persistent VM with `managed=no`. You can update eligible PCI `hostdev` entries and detach a VF from all referencing stopped persistent VMs.
- In MIG mode, view existing GIs and CIs, including GIs without `+gfx` that occupy candidate placements. Create or delete GIs and CIs and see the parent GI for each configured VF.
- Use **Startup restore settings** to manage saved modes, GI layouts, VFs, and vGPU types. Toggle changes apply at the next host boot. libvirt stores VM assignments in the persistent VM definition.
- Inspect warnings and diagnostic JSON in Cockpit. The system journal records the operation, target, and result under `vgpu-web-cockpit`.

## 対応する vGPU モード

| モード | このアドオンでできること |
| --- | --- |
| **Equal-Size** | 物理 GPU 上に、同じフレームバッファ容量のタイムスライス vGPU を構成します。 |
| **Mixed-Size** | L40S などの対応 GPU 上に、異なるフレームバッファ容量のタイムスライス vGPU を混在させます。ドライバーが現在の構成で作成可能と報告したプロファイルから選択します。 |
| **MIG** | RTX PRO 6000 / 4500 Blackwell Server Edition で、グラフィックス対応の GI（`+gfx`）と既定 CI を作成し、VF 上の MIG-backed vGPU を親 GI に配置します。 |

構成対象は NVIDIA vendor-specific VFIO の SR-IOV VF です。L40S などでは MIG の選択肢を非表示にします。アドオンでの Mixed-Size 切り替えは、MIG 無効時の物理 GPU が対象です。GPU・ホスト OS・構成方式の組み合わせは、プラットフォーム別の NVIDIA 対応表で確認してください。vGPU 21.0 の Ubuntu 向け Mixed-Size 表では、RTX PRO 6000 / 4500 Blackwell Server Edition と L40S の対象 OS に Ubuntu 26.04 の記載がありません。 [RHEL KVM 対応表](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-red-hat-el-kvm/validated-platforms.html) · [Ubuntu 対応表](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-release-notes-ubuntu/validated-platforms.html)

## vGPU スケジューラ

**vGPU スケジューラ**タブでは、選択した GPU の現在の方式と、ドライバーが報告する設定範囲を確認できます。

| スケジューラ | GPU 時間の配分 |
| --- | --- |
| **Best Effort** | 他の vGPU が使っていない GPU 時間を利用できます。 |
| **Equal Share** | 稼働中の vGPU に GPU 時間を均等配分します。稼働数に応じて各 vGPU の取り分が変わります。 |
| **Fixed Share** | 各 vGPU に、vGPU タイプに応じた固定の取り分を割り当てます。 |

- **管理者アクセス**を有効にします。変更前に、対象 GPU を使用するすべての VM を停止し、対象 GPU のすべての VF で vGPU プロファイルを未設定にしてください。**Active vGPUs** が 0 であることを確認します。
- 方式を選び、**変更案を検証 → スケジューラを適用**の順に進みます。Equal Share／Fixed Share では、報告された範囲内で周波数と平均化係数を指定できます。**ドライバー既定値**を選ぶと値はドライバーに委ねます。適用後は**現在のスケジューラ**欄を確認します。
- 変更対象は MIG 無効の物理 GPU です。MIG 有効時は選択した GI の現在の方式を照会できます。この版では Mixed-Size での Fixed Share の適用を制限しています。
- スケジューラ設定は一時的です。ホスト再起動、ドライバー再ロード、VF 有効化で失われます。**再起動後の復元**の対象外です。

[NVIDIA vGPU スケジューラガイド](https://docs.nvidia.com/vgpu/21.0/grid-vgpu-user-guide/changing-vgpu-scheduling-policy.html)

## 対応機能

- 物理 GPU ごとに現在の構成方式、PCI アドレス、SR-IOV VF、作成可能なプロファイル、VM 参照を確認できます。接続には既設 Cockpit のログインと TLS 設定を使用します。
- **管理者アクセス**でモード変更、VF の有効化、vGPU タイプの設定・クリア、停止中の永続 VM への `managed=no` での割り当てができます。対象の PCI `hostdev` 定義の更新や、VF を参照する停止中 VM からの一括解除にも対応します。
- MIG のときは GI/CI を作成・削除でき、VF の親 GI を確認できます。配置を占有する `+gfx` なしの既存 GI も表示します。
- **再起動後の復元設定**でモード、GI 配置、VF、vGPU タイプを管理できます。トグルの変更は次回起動時の復元に反映され、VM の割り当ては libvirt の永続定義に保存されます。
- Cockpit で警告と診断 JSON を確認できます。操作、対象、結果は `vgpu-web-cockpit` としてシステムジャーナルに記録されます。

## Install or upgrade / 導入と更新

Prepare Cockpit, Python 3, libvirt, and a compatible NVIDIA vGPU Manager on the KVM host. Copy and extract the ZIP, then run the bundled installer as a regular user with sudo access. The installer is `vgpu-web/deploy/install-cockpit.sh` on RHEL and `vgpu-web/deploy/install-cockpit-ubuntu.sh` on Ubuntu. Sign in to Cockpit again after installation. For upgrades, rerun the installer from the updated ZIP to carry forward the saved restore settings. See the installation guide in the download table for the selected host.

KVM ホストに Cockpit、Python 3、libvirt、対応する NVIDIA vGPU Manager を用意します。ZIP を展開し、sudo を使える一般ユーザーで、RHEL は `vgpu-web/deploy/install-cockpit.sh`、Ubuntu は `vgpu-web/deploy/install-cockpit-ubuntu.sh` を実行します。導入後、Cockpit にログインし直します。更新時は新しい ZIP から同じインストーラーを実行すると、保存済みの復元設定を引き継ぎます。詳細はダウンロード表の各導入手順を参照してください。

## Screenshots / 画面例

### English

<details>
<summary>VFs and assignments</summary>

![VFs and assignments](docs/images/vf-assignments-en.png)

</details>

<details>
<summary>GPU configuration</summary>

![GPU configuration](docs/images/gpu-configuration-en.png)

</details>

<details>
<summary>Startup restore</summary>

![Startup restore](docs/images/startup-restore-en.png)

</details>

<details>
<summary>vGPU scheduler</summary>

![vGPU scheduler](docs/images/scheduler-en.png)

</details>

### 日本語

<details>
<summary>VF と割り当て</summary>

![VF と割り当て](docs/images/vf-assignments-ja.png)

</details>

<details>
<summary>GPU 構成</summary>

![GPU 構成](docs/images/gpu-configuration-ja.png)

</details>

<details>
<summary>再起動後の復元</summary>

![再起動後の復元](docs/images/startup-restore-ja.png)

</details>

<details>
<summary>vGPU スケジューラ</summary>

![vGPU スケジューラ](docs/images/scheduler-ja.png)

</details>
