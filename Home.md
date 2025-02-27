![[https://drive.google.com/file/d/1D2UYLa01dhi20THqr8Mabtw_j-SKVsml/view]]
![th](https://github.com/user-attachments/assets/e4dbe69d-83e9-494f-81e4-9f363421e092)

### **Module-by-Module Functional Explanation**  
Here’s a breakdown of each module’s role and functionality within the **Linux Pilot** project:

---

#### **1. `cmd_receiver.py`**  
**Purpose**: Acts as the **backend server** to execute Linux commands.  
**Functionality**:  
- Initializes a Flask server with an endpoint `/execute`.  
- Accepts POST requests containing a `command` in JSON format.  
- Uses `subprocess.run()` to execute the command on the host system.  
- Returns the command’s output (stdout/stderr) as a JSON response.  

**Key Flow**:  
```python
Request → Extract command → Execute via subprocess → Return output
```

---

#### **2. `cmd_sender.py`**  
**Purpose**: Serves as the **client** to communicate with `cmd_receiver.py`.  
**Functionality**:  
- Defines a `HostSetup` class initialized with a target IP/port (e.g., `192.168.130.149:12345`).  
- The `send_and_execute(command)` method:  
  - Constructs a POST request to the server’s `/execute` endpoint.  
  - Sends the command in JSON format.  
  - (Incomplete in code) Intended to handle the server’s response.  

**Key Flow**:  
```python
Command → Package as JSON → POST to server → Forward response
```

---

#### **3. `main.py`**  
**Purpose**: Core application integrating **NLP**, **command mapping**, and **execution**.  
**Functionality**:  
- Initializes a Flask web app and loads:  
  - A pre-trained `SentenceTransformer` model for NLP.  
  - `mappings.csv` to map natural language queries to commands (e.g., "Check disk space" → `df -h`).  
- Uses cosine similarity to match user queries to predefined commands in `mappings.csv`.  
- Instantiates `message_sender` (`cmd_sender.HostSetup`) to forward validated commands to `cmd_receiver.py`.  
- (Incomplete) A `Handler_in` class likely handles intermediate logic between NLP matching and execution.  

**Key Flow**:  
```python
User Query → NLP Embedding → Match with mappings.csv → Send command via cmd_sender
```

---

#### **4. `Fetcher.py`**  
**Purpose**: Extracts structured data (emails, IPs, phone numbers) from text.  
**Functionality**:  
- The `Fetch` class uses regex patterns to identify:  
  - **Emails**: `[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}`  
  - **IPv4/IPv6 Addresses**: `\d+\.\d+\.\d+\.\d+` and IPv6 pattern.  
  - **Phone Numbers**: `\d{10}`.  
- Used to parse user queries for parameters (e.g., "Ping 192.168.1.1" extracts the IP).  

**Example**:  
```python
text = "Contact admin@example.com or 192.168.1.1"
fetcher = Fetch(text)
print(fetcher.emails())  # Returns ["admin@example.com"]
```

---

#### **5. `Handler_control.py`**  
**Purpose**: Dynamically constructs commands using **JSON templates**.  
**Functionality**:  
- The `Handler` class loads JSON files from `Handlers/frames/` (e.g., `CheckDiskSpace.json`).  
- Each JSON frame defines:  
  - **arguments**: Parameters required for the command (e.g., `directory` for `ls <directory>`).  
  - **representation**: The actual command template (e.g., `ls <directory>`).  
- Combines user-provided arguments with the template to generate executable commands.  

**Example**:  
For `ListFiles.json`:  
```json
{
  "arguments": {"Directory": ["Enter directory", null]},
  "representation": "ls <Directory>"
}
```  
If the user provides `Directory="/home"`, the handler generates `ls /home`.

---

#### **6. `mappings.csv`**  
**Purpose**: Maps natural language queries to Linux commands.  
**Structure**:  
```csv
description,keyword,command
"Check disk space",CheckDiskSpace,"df -h"
"List all files directory",ListFiles,"ls"
```  
**Functionality**:  
- Serves as the reference dataset for the NLP model.  
- The `keyword` column links to JSON frames in `Handlers/frames/`.  

---

#### **7. JSON Frames (Handlers/frames/)**  
**Purpose**: Define command templates and required arguments.  
**Examples**:  
- **`ChangePermissions.json`**:  
  ```json
  {
    "arguments": {
      "permissions": ["Enter permissions", null],
      "file": ["Enter file", null]
    },
    "representation": "chmod <permissions> <file>"
  }
  ```  
- **`PingServer.json`**:  
  ```json
  {
    "arguments": {"server": ["Enter server", null]},
    "representation": "ping <server>"
  }
  ```  

**Functionality**:  
- Enable modular command management. New commands can be added by creating JSON files.  

---

#### **8. Frontend (`templates/index.html`)**  
**Purpose**: Provides a user interface for inputting queries.  
**Functionality**:  
- Renders a simple HTML/CSS interface with a chat-like input box.  
- (Assumed) Submits queries to `main.py` for processing.  
- Lacks JavaScript for dynamic updates (e.g., showing command results).  

---

#### **9. Testing Modules**  
- **`fetcher_testing.py`**: Validates `Fetcher`’s regex patterns.  
  ```python
  text = "Contact john@example.com or 192.168.1.1"
  fetcher = Fetch(text)
  assert fetcher.emails() == ["john@example.com"]
  ```  
- **Other Tests**: Likely validate command execution and NLP matching.  

---

### **Workflow Summary**  
1. **User Input**: A query like *"List files in /home"* is submitted via the frontend.  
2. **NLP Matching**: `main.py` uses `SentenceTransformer` to map the query to `ListFiles` from `mappings.csv`.  
3. **Argument Extraction**: `Fetcher` parses "/home" from the query.  
4. **Command Generation**: `Handler_control.py` loads `ListFiles.json`, inserts "/home" into `ls <Directory>`.  
5. **Execution**: `cmd_sender` sends `ls /home` to `cmd_receiver`, which runs it and returns the output.  

Each module collaborates to translate natural language into executable Linux commands seamlessly.