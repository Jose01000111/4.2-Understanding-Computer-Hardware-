## 4.2 Understanding Computer Hardware (weight: 2)
**Weight:** 2  

**Description:**  
Familiarity with the components that go into building desktop and server computers.

**Notes:**  
- 💻 **Hardware:** Physical components that make up a computer system.  
- 🖥️ **Motherboards:** Main circuit board; connects CPU, RAM, drives, and peripherals.  
- 🧠 **Processors (CPU):** Executes instructions; multi-core improves multitasking.  
- ⚡ **Power supplies:** Provide stable voltage to components; check wattage for compatibility.  
- 💿 **Optical drives:** Read/write CDs/DVDs; less common in modern systems.  
- 🖱️ **Peripherals:** External devices like keyboard, mouse, printer, monitors.  
- 💽 **Hard drives / SSDs:** Storage devices; SSDs faster, no moving parts.  
- 🔢 **Partitions:** Logical divisions of storage; Linux uses `/dev/sd*` naming for drives (e.g., `/dev/sda1`).  
- 🛠️ **Drivers:** Software that allows the OS to communicate with hardware.  

**Partial List of Key Knowledge (in order):**
- **Motherboards, processors, power supplies, optical drives, peripherals** — Understand function and purpose.  
- **Hard drives, solid state disks and partitions, /dev/sd*** — Identify device naming and storage types.  
- **Drivers** — Required for OS to manage hardware; check with `lsmod` or `lspci`.  

**Commands / Practice:**  
- `lsblk` — List block devices (hard drives, partitions) 💽  
- `lspci` — Show PCI devices (network cards, graphics, peripherals) 🖥️  
- `lsmod` — Show loaded kernel modules (drivers) 🛠️  
- `df -h` — Check mounted partitions and disk usage 📂  
