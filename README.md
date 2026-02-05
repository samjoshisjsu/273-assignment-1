# Deliverables
1. Repo link
2. README updates:
   - how to run locally
## Run Service A
```bash
cd service-a
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Run Service B (new terminal)
```bash
cd service-b
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
## success + failure proof (curl output or screenshot)
   - <img width="570" height="371" alt="image" src="https://github.com/user-attachments/assets/5de078b6-5cea-4b18-9cc3-a5c9e52afa85" />
     <img width="570" height="371" alt="image" src="https://github.com/user-attachments/assets/131d9cbc-7604-43b1-94df-3c1c493f5c26" />

   - <img width="570" height="371" alt="image" src="https://github.com/user-attachments/assets/157afee3-bc24-4276-963c-4d5dbcef1ef8" />

## 1 short paragraph: “What makes this distributed?”
   -    Two processes on the same machine talking to each other is considered a local distributed system (or parallel system) because they emulate the characteristics of networked components. They act "distributed" through Inter-Process Communication (IPC), which simulates network communication locally: 
Message Passing (Socket/Localhost): They communicate using network protocols (TCP/IP) over the loopback interface (127.0.0.1), treating each other as network nodes.
Shared Memory/Pipes: They use operating system mechanisms to exchange data without a physical network, acting as autonomous nodes sharing a resource.
Decoupling: Similar to distributed systems, these processes often run independently, have separate memory spaces, and can fail without crashing the other. 
While they don't have network latency, they share the same architectural principles of collaboration, message-based interaction, and autonomy.
