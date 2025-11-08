# travel_ai

//các bước chạy chương trình 
bước 1 : dowload file trên githup về vscode và giải nén
bước 2: pip install -r requirements.txt
bước 3: mở colap và chạy 
!sudo apt update
!sudo apt install -y pciutils
!curl -fsSL https://ollama.com/install.sh | sh

import os
env = os.environ.copy()
env["OLLAMA_HOST"] = "0.0.0.0"
env["OLLAMA_ORIGINS"] = "*"

import subprocess
def run_ollama_serve():
  subprocess.Popen(["ollama", "serve"], env=env)

import threading
thread = threading.Thread(target=run_ollama_serve)
thread.start()

import time
time.sleep(5)

bước 4 chạy tiếp:
!ollama pull llama3
!curl http://localhost:11434/api/generate -d '{ "model": "llama3", "prompt": "Who are you?", "stream": false}'

//curl http://n2.ckey.vn:2421/api/generate -d '{ "model": "llama3", "prompt": "Who are you?", "stream": false}'
       
bước 5 :
!pip install colab-xterm
%load_ext colabxterm
%xterm

// TODO: Chạy lệnh dưới để tunnel ra bên ngoài CHÚ Ý: NHẤN PHẢI RỒI CHỌN COPY TRONG MENU, NẾU BẤM CTRL + C SẼ TẮT KẾT NỐI
//ssh -p 443 -R0:localhost:11434 qr@a.pinggy.io

bước 6:
 Thay "http://localhost:11434" bằng link sinh ra từ pingy.io, ví dụ nếu thấy "http://bsqlv-34-125-123-92.a.free.pinggy.link"

// URL server Ollama (đảm bảo có /api/generate ở cuối)
OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://ybuuc-35-247-25-41.a.free.pinggy.link/api/generate")
MODEL = os.environ.get("OLLAMA_MODEL", "llama3")
!curl http://tytji-34-124-205-38.a.free.pinggy.link/api/generate -d '{ "model": "llama3", "prompt": "Tell me a joke", "stream": false}'

 bước 7: chạy
 !ollama pull llama3

 
 bước 8: chạy tiếp
 Test gọi Ollama cục bộ
%pip install ollama
import ollama
response = ollama.chat(model='llama3', messages=[
  {
    'role': 'user',
    'content': 'Tell me a joke',
  },
])
count = response["eval_count"]
time = response["eval_duration"] / 1000000000
avg_tokens = round(count / time, 1)
print(f'{avg_tokens} tokens/s')
print(response['message']['content'])


bước 9
mở terminal trên vscode chạy:
uvicorn backend.ollama_server:app --reload

Nếu hiển thị:

INFO:     Uvicorn running on http://127.0.0.1:8000


→ là đã hoạt động bình thường.

bước 10 :mở thêm 1 terminal nữa  (vẫn cùng trong 1 thư mục dự án ) chạy:
streamlit run streamlit_app.py

