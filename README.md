# README – Distributed Matrix Multiplication

This project demonstrates **distributed matrix multiplication** using two virtual machines (VMs) with different IP addresses.  
One VM runs the **master.py** script, while the other (a **clone**) runs **worker.py**.

---

### 🔧 How It Works

1. **Master:**  
   - Generates two random matrices.  
   - Splits the first matrix into two halves.  
   - Computes the top half locally and sends the bottom half to the worker.  
   - Receives the worker’s computed result and combines both halves to form the final matrix.

2. **Worker:**  
   - Waits for a connection from the master.  
   - Receives the matrix rows and performs the multiplication.  
   - Sends the computed result back to the master.

---

### ▶️ How to Run

1. On the **worker VM**, start the worker:  
   ```bash
   python3 worker.py
   ```

2. On the **master VM**, start the master:  
   ```bash
   python3 master.py
   ```

3. Enter the matrix size when prompted.

> ⚠️ Ensure both VMs use the **same port number** and are connected to the same network.
