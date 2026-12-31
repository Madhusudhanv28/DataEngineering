# PySpark Environment Setup Guide

## 1. Project Overview

This guide documents the setup of a local PySpark development environment on Windows using:

- Visual Studio Code
- Python 3.14
- Java JDK 17
- Apache Spark through PySpark
- Jupyter Notebook
- PowerShell terminal

**Project directory:**

```text
C:\Users\Home\Documents\Data Engineering\Pyspark
```

**Virtual environment directory:**

```text
C:\Users\Home\Documents\Data Engineering\Pyspark\.venv
```

The virtual environment keeps the PySpark project's Python packages separate from other projects.

---

## 2. Software Installed and Versions

| Software | Version |
|---|---|
| Python | 3.14.11 (64-bit) |
| Java | Microsoft OpenJDK 17.0.21.1 LTS |
| PySpark | 4.3.0 |
| Pandas | 3.1.2 |
| PyArrow | 27.0.0 |
| Jupyter | Installed |
| IPython Kernel | Installed |
| pip | Upgraded |

### Python installation path

```text
C:\Users\Home\AppData\Local\Programs\Python\Python314
```

Python executable:

```text
C:\Users\Home\AppData\Local\Programs\Python\Python314\python.exe
```

### Java installation path

```text
C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot
```

This is the Java installation used by Spark.

---

## 3. Creating the Python Virtual Environment

We created a separate virtual environment for the PySpark project using Python 3.14.

Open the VS Code PowerShell terminal and navigate to the project directory:

```powershell
cd "C:\Users\Home\Documents\Data Engineering\Pyspark"
```

Create the environment using the full Python executable path:

```powershell
& "C:\Users\Home\AppData\Local\Programs\Python\Python314\python.exe" -m venv .venv
```

This creates a `.venv` directory inside the project.

### Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

After activation, the terminal displays:

```text
(.venv) PS C:\Users\Home\Documents\Data Engineering\Pyspark>
```

This confirms that the virtual environment is active.

---

## 4. Configuring Java Environment Variables

Spark requires Java to execute its JVM-based processing engine.

We configured the following environment variables in PowerShell:

```powershell
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

### What these commands do

- `JAVA_HOME` points to the Java installation directory.
- `Path` allows Windows to locate Java executables such as `java.exe`.

**Important:** These commands configure the variables for the current PowerShell session only. If a new terminal is opened, they may need to be run again unless configured permanently in Windows.

### Verify Java

```powershell
java -version
```

Expected: Microsoft OpenJDK 17.

Check the Java home variable:

```powershell
$env:JAVA_HOME
```

Expected path:

```text
C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot
```

---

## 5. Installing Python Packages

With `.venv` activated, we installed the required packages.

### Upgrade pip

```powershell
python -m pip install --upgrade pip
```

This updates Python's package installer.

### Install PySpark and supporting packages

```powershell
python -m pip install pyspark==4.3.0 pandas pyarrow jupyter ipykernel
```

### Purpose of each package

| Package | Purpose |
|---|---|
| PySpark | Python interface for Apache Spark |
| Pandas | Python library for data manipulation |
| PyArrow | Columnar data processing and Pandas/Spark interoperability |
| Jupyter | Runs interactive notebooks |
| IPykernel | Connects the Python environment to Jupyter notebooks |

---

## 6. Registering the Jupyter Kernel

The Python virtual environment can be registered as a named Jupyter kernel.

Run this command in the VS Code PowerShell terminal:

```powershell
python -m ipykernel install --user --name pyspark314 --display-name "Python 3.14 (PySpark)"
```

This makes the environment identifiable when choosing a notebook kernel.

In VS Code, open the notebook and use **Select Kernel** to choose:

```text
Python 3.14 (PySpark)
```

The selected notebook interpreter should point to:

```text
C:\Users\Home\Documents\Data Engineering\Pyspark\.venv\Scripts\python.exe
```

---

## 7. Verifying the Python Environment

We ran this command in the VS Code PowerShell terminal:

```powershell
python -c "import sys, pyspark, pandas, pyarrow; print('Python:', sys.version); print('Python Path:', sys.executable); print('PySpark:', pyspark.__version__); print('Pandas:', pandas.__version__); print('PyArrow:', pyarrow.__version__)"
```

Confirmed output:

```text
Python: 3.14.11
Python Path: C:\Users\Home\Documents\Data Engineering\Pyspark\.venv\Scripts\python.exe
PySpark: 4.3.0
Pandas: 3.1.2
PyArrow: 27.0.0
```

This confirms that the required Python packages are installed in the correct virtual environment.

---

## 8. Initial Spark Configuration

We imported the SparkSession class:

```python
from pyspark.sql import SparkSession
```

Then created the Spark session:

```python
spark = SparkSession.builder \
    .appName("DataEngineering") \
    .master("local[*]") \
    .getOrCreate()

print("Spark Version:", spark.version)
print("Spark Session Created Successfully!")
```

### Understanding the configuration

| Configuration | Explanation |
|---|---|
| `SparkSession.builder` | Starts Spark session configuration |
| `appName()` | Sets the application name |
| `master("local[*]")` | Runs Spark locally using all available CPU cores |
| `getOrCreate()` | Creates a session or reuses an existing session |

**Note:** `local[*]` is a local execution configuration. It does not create a multi-machine cluster.

---

## 9. Troubleshooting: Python Worker Connection Timeout

### Error encountered

When running:

```python
df.show()
```

we encountered:

```text
java.net.SocketTimeoutException:
Timed out while waiting for the Python worker to connect back
```

### What was happening?

Spark uses Java for its execution engine and launches Python worker processes to execute Python-related tasks.

The Java process was timing out while waiting for the Python worker to connect back.

### Fix 1: Configure the Python worker executable

We restarted the Jupyter kernel and added this code at the very beginning of the notebook, before creating the Spark session:

```python
import os
import sys

# Use the current notebook Python environment for Spark workers
os.environ["PYSPARK_PYTHON"] = sys.executable
os.environ["PYSPARK_DRIVER_PYTHON"] = sys.executable

print("Python executable:", sys.executable)
print("PySpark worker:", os.environ["PYSPARK_PYTHON"])
```

**Explanation:**

- `sys.executable` identifies the Python interpreter currently running the notebook.
- `PYSPARK_PYTHON` tells Spark which Python executable to use for workers.
- `PYSPARK_DRIVER_PYTHON` identifies the Python executable for the driver process.

This ensures that Spark uses the project's Python 3.14 virtual environment.

### Fix 2: Configure local network binding

We created the Spark session with explicit local network settings:

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("DataEngineering") \
    .master("local[*]") \
    .config("spark.driver.host", "127.0.0.1") \
    .config("spark.driver.bindAddress", "127.0.0.1") \
    .getOrCreate()

print("Spark Version:", spark.version)
print("Spark Session Created Successfully!")
```

**Explanation:**

- `spark.driver.host` sets the driver's advertised local address.
- `spark.driver.bindAddress` tells the driver to bind to the local loopback interface.

These settings helped resolve the local worker connection issue.

**Important:** Both the Python worker environment variables and network settings must be applied before the Spark session is created.

---

## 10. Final Working Spark Test

After applying the fixes, we successfully created and displayed a Spark DataFrame.

```python
data = [
    (1, "John"),
    (2, "Sarah"),
    (3, "Mike")
]

columns = ["id", "name"]

df = spark.createDataFrame(data, columns)

df.show()
```

Expected output:

```text
+---+-----+
| id| name|
+---+-----+
|  1| John|
|  2|Sarah|
|  3| Mike|
+---+-----+
```

**Result:** Spark successfully created the DataFrame and executed the operation.

---

## 11. Recommended Notebook Startup Order

For future notebooks, follow this order.

### Code Cell 1 — Configure Python workers

```python
import os
import sys

os.environ["PYSPARK_PYTHON"] = sys.executable
os.environ["PYSPARK_DRIVER_PYTHON"] = sys.executable
```

### Code Cell 2 — Import Spark libraries

```python
from pyspark.sql import SparkSession
from pyspark.sql import functions as F
from pyspark.sql.types import *
```

### Code Cell 3 — Create Spark session

```python
spark = SparkSession.builder \
    .appName("DataEngineering") \
    .master("local[*]") \
    .config("spark.driver.host", "127.0.0.1") \
    .config("spark.driver.bindAddress", "127.0.0.1") \
    .getOrCreate()
```

### Code Cell 4 — Verify Spark

```python
print("Spark Version:", spark.version)
print("Spark Session:", spark)
```

### Code Cell 5 — Create a test DataFrame

```python
data = [(1, "John"), (2, "Sarah"), (3, "Mike")]

columns = ["id", "name"]

df = spark.createDataFrame(data, columns)

df.show()
```

---

## 12. Project Structure

Our project will follow this structure:

```text
Pyspark/
│
├── .venv/
│
├── pyspark_basics.ipynb
│
└── PYSPARK_SETUP_GUIDE.md
```

The `.venv` folder contains the Python environment and installed packages.

The notebook contains our PySpark lessons and practical exercises.

This guide documents the environment setup and troubleshooting steps.

---

## 13. Important Notes for Future Use

1. Activate `.venv` before installing packages or running terminal-based Python commands.
2. Select the correct Python 3.14 kernel in every new notebook.
3. Set `JAVA_HOME` in a new PowerShell session if it has not been configured permanently.
4. Set the PySpark worker environment variables before starting Spark.
5. Apply the local network binding settings when creating the Spark session.
6. Restart the notebook kernel before recreating Spark after changing startup configuration.
7. Avoid deleting `.venv` unless you intend to recreate the environment.

### Environment status

**Successfully verified:**
- Python 3.14.11 environment
- PySpark 4.3.0 installation
- Pandas and PyArrow installations
- Spark session creation
- Spark DataFrame creation
- `df.show()` execution after applying the worker and network configuration

**Setup note:** The named Jupyter kernel registration command is included above as the setup step; its successful execution should be confirmed separately if needed.

### JAVA_HOME Configuration

JAVA_HOME is permanently configured at the Windows Machine level.

Java installation:
C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot\

This means Java remains accessible after closing the terminal
or restarting the computer. We do not need to configure
JAVA_HOME manually every time.

### Verifying Java Environment Variables

We used these four PowerShell commands to verify our Java configuration:

**1. Check Java version**
```powershell
java -version
```
Checks the installed Java version and confirms Java is accessible.

**2. Check current terminal path**
```powershell
$env:JAVA_HOME
```
Displays the Java path available in the current terminal.

**3. Check permanent Machine-level setting**
```powershell
[Environment]::GetEnvironmentVariable("JAVA_HOME", "Machine")
```
Checks whether `JAVA_HOME` is permanently configured for all Windows users.

**4. Check permanent User-level setting**
```powershell
[Environment]::GetEnvironmentVariable("JAVA_HOME", "User")
```
Checks whether `JAVA_HOME` is configured for the current Windows user.

**Java installation path:**
```text
C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot\
```

**Our result:** The current terminal and Machine-level checks returned the same path, confirming that `JAVA_HOME` is permanently configured at the Windows Machine level.