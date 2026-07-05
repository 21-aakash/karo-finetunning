Fine-Tuned My First LLM... and accidentally went down a rabbit hole.
A few days ago, I thought:
"How hard can it be to train my own AI code reviewer?"
It started with 20 bug-detection examples and a simple idea: build an AI that can review code, find bugs, and explain them.
Then things escalated.
I generated hundreds of training examples, built a benchmark dataset, wrote evaluation scripts, downloaded Qwen2.5-1.5B, set up CUDA, LoRA fine-tuning, and spent an unhealthy amount of time staring at terminal windows while the training is going on.
Some highlights from the journey:
✅ Built a custom dataset with 452+ code review examples
✅ Created a benchmark pipeline with 100 test cases
✅ Fine-tuned Qwen2.5-1.5B (Yes, a small model) locally using LoRA.
✅ Got GPU training running on my tiny 6GB of VRAM
✅ Built automated evaluation and testing scripts
❌ Broke my environment multiple times ;(
❌ Fought dependency issues 😭 
After fixing the evaluation, I discovered something much more interesting:
Fine-tuning doesn't magically make a model better at everything.
My training data was mostly focused on algorithm and data-structure bugs, while my benchmark covered SQL, security, regex edge cases, and other topics. The result? A firsthand lesson in the tradeoff between specialization and generalization.
Honestly, the biggest takeaway wasn't the final score.
It was learning how much engineering happens around AI models:
• Dataset creation
• Benchmark design
• Evaluation pipelines
• Training infrastructure
• Debugging dependencies
• GPU optimization
By the end, I had a complete end-to-end fine-tuning pipeline running locally and a much better understanding of how LLMs actually work under the hood.
Definitely one of the most frustrating and rewarding projects I've worked on recently.
This project gave me my first hands-on experience with the full LLM lifecycle from dataset creation and fine-tuning to benchmarking and evaluation and I'm excited to keep building in this space.
GitHub repo - https://lnkd.in/dSZSkSNk