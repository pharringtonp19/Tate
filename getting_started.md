variables
- `key`
- `ip_address`

1) Connect
   `ssh -i ~/.ssh/key.pem ubuntu@ip_address`

3) Create Virtual Environment
  `python3 -m venv .venv`

4) Activate Virtual Environment
   `source .venv/bin/activate`

5) Update Pip
   `python -m pip install -U pip`

6) Install PyTorch
   `pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/test/cu128`
   
8) Install the Others
     `pip install --upgrade accelerate transformers kernels datasets peft`
