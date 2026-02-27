# 数据准备
运行python data_trans.py 获取数据
# 环境准备
llama_factory安装，至少需要3.11版本
git clone --depth 1 https://github.com/hiyouga/LLaMA-Factory.git
cd LLaMA-Factory
pip install -e .
pip install -r requirements/metrics.txt
pip install bitsandbytes>=0.39.0
# 微调
利用llama-factory微调，设置参数
LORA秩56 缩放系数128 batch_size 16 切断长度设置为512

LORA 与 QLORA对比