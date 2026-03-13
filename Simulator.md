# 🖥️ Simulator Setup Guide

This guide will help you set up the Bumblebee simulation environment on your personal computer.

Choose the instructions for your operating system below.

---

## 🍎 Mac (Apple Silicon — M1/M2/M3/M4)

We use **UTM** — a free virtual machine app for macOS.

### Step 1 — Install UTM

Download and install UTM from the official website:
👉 [https://mac.getutm.app](https://mac.getutm.app)

### Step 2 — Download the VM image

Download the Bumblebee virtual machine image for Apple Silicon:

> 📥 **[Download link — add here]**

### Step 3 — Import the image

1. Open UTM
2. Click **+** → **Open...** (or drag and drop the `.utm` file)
3. The machine will appear in the sidebar

### Step 4 — Configure CPU, RAM and Disk

1. Select the machine in the sidebar but **do not start it yet**
2. Click the **Edit** button (pencil icon)
3. Go to **System** tab:
   - **CPU Cores:** set to `4` (minimum `2`)
   - **RAM:** set to `4096 MB` (4 GB minimum, 6144 MB recommended)
4. Go to **Drives** tab:
   - Make sure disk size is at least **15 GB**
5. Click **Save**

### Step 5 — Launch the VM

1. Select the machine and click **▶ Play**
2. Wait for Ubuntu to boot
3. Login credentials:
   - **User:** `bumblebee`
   - **Password:** `bumblebee`

### Step 6 — Launch the simulator

Open a terminal inside the VM and run:

```bash
roslaunch bumblebee_simulation simulator.launch
```

---

## 🪟 Windows

We use **VirtualBox** — a free virtual machine app for Windows.

### Step 1 — Install VirtualBox

Download and install VirtualBox from the official website:
👉 [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

### Step 2 — Download the VM image

Download the Bumblebee virtual machine image for Windows:

> 📥 **[Download link — add here]**

### Step 3 — Import the image

1. Open VirtualBox
2. Go to **File → Import Appliance...**
3. Select the downloaded `.ova` file
4. Click **Next → Import**

### Step 4 — Configure CPU, RAM and Disk

1. Select the machine in the list but **do not start it yet**
2. Click **Settings** (gear icon)
3. Go to **System → Motherboard** tab:
   - **Base Memory (RAM):** set to `4096 MB` (4 GB minimum, 6144 MB recommended)
4. Go to **System → Processor** tab:
   - **CPU Cores:** set to `4` (minimum `2`)
   - Enable **PAE/NX** if available
5. Go to **Display** tab:
   - **Video Memory:** set to `128 MB`
   - Enable **3D Acceleration** if available
6. Click **OK**

> **Note:** Do not allocate more than half of your computer's total RAM to the VM.

### Step 5 — Launch the VM

1. Select the machine and click **Start**
2. Wait for Ubuntu to boot
3. Login credentials:
   - **User:** `bumblebee`
   - **Password:** `bumblebee`

### Step 6 — Launch the simulator

Open a terminal inside the VM and run:

```bash
roslaunch bumblebee_simulation simulator.launch
```

---

## ⚠️ System Requirements

| | Minimum | Recommended |
|---|---|---|
| RAM (total on your machine) | 8 GB | 16 GB+ |
| RAM (allocated to VM) | 4 GB | 6 GB+ |
| Disk space | 15 GB free | 20 GB+ |
| CPU cores (allocated to VM) | 2 | 4 |

> **Tip:** If Gazebo is slow or crashes, try launching without the GUI:
> ```bash
> roslaunch bumblebee_simulation simulator.launch gui:=false
> ```

---

## ❓ Having Issues?

Check the full troubleshooting guide in the wiki:
👉 **[Bumblebee Students Wiki](https://github.com/ermoluk/bumblebee-students/wiki)**
