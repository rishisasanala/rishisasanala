# Hi, I'm Rishi

**AI Engineer in Hyderabad, India.** I build LLM and RAG applications, AI agents, and robots that learn in simulation. Most of the projects below have public code, and two of them run live in your browser.

[LinkedIn](https://www.linkedin.com/in/rishik-uttej-sasanala-154091234) · [Hugging Face](https://huggingface.co/RishikUttejSasanala) · [Email](mailto:rishisasanala@gmail.com) · [All projects and write-ups](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey)

## Try these now

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://teleop.yellowsea-1b2af215.centralindia.azurecontainerapps.io/"><img src="assets/vision-rl.gif" width="100%" alt="A simulated robot arm picks up a red block and places it on the blue zone. A banner confirms the instruction is done."></a>
      <br>
      <b><a href="https://teleop.yellowsea-1b2af215.centralindia.azurecontainerapps.io/">Give the robot arm an instruction</a></b>
      <br>
      Type "put the red block in the blue zone", or take the controls yourself.
    </td>
    <td width="50%" valign="top">
      <a href="https://abcd.yellowsea-1b2af215.centralindia.azurecontainerapps.io/"><img src="assets/pick-place-abcd.gif" width="100%" alt="A simulated robot arm between four stations picks up a red block at station A, swings round and carries it to station C."></a>
      <br>
      <b><a href="https://abcd.yellowsea-1b2af215.centralindia.azurecontainerapps.io/">Send a block to another station</a></b>
      <br>
      Type "move the block to station C" and watch the arm carry it there.
    </td>
  </tr>
</table>

No sign-in needed. After a quiet spell, the servers take 20 to 25 seconds to wake up.

## What I've built

### LLMs, voice and agents

- **[Yodha](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey/tree/main/projects/telugu-voice-assistant)**: a Telugu voice assistant for vehicle questions. It listens, answers with Gemini and speaks back in Telugu, sentence by sentence. **Live on Azure, with 180+ tests before every release.** The [code](https://github.com/SEVT-Logistics-Private-Limited/tiny-llm-jetson/tree/main/voice-assistant) also has a RAG pipeline over vehicle manuals (ChromaDB, multilingual-e5) with its own scoring tool.
- **YODA**: a marketing platform run by a team of AI agents for planning, research, content, ad copy and analytics. FastAPI, PostgreSQL and pgvector, with a Next.js client portal. **It has run its first live client campaign.** The code is private.
- **[Tiny-LLM](https://github.com/SEVT-Logistics-Private-Limited/tiny-llm-jetson)**: GPT-style transformers written from scratch in PyTorch. I trained a **25M-parameter Telugu model**, and scaled test runs from 984 to **3.07 billion parameters** to find the limits of a Jetson Orin Nano and a single A100. The models are on [Hugging Face](https://huggingface.co/RishikUttejSasanala).

### Robots in simulation

- **[Vision-RL Pick-and-Place](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey/tree/main/projects/vision-rl-pickplace)**: a robot arm finds a block with its camera and picks it up with a skill it learned by reinforcement learning. **3,600 of 3,600 test runs pass.**
- **[Pick & Place ABCD](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey/tree/main/projects/pickplace-abcd)**: the same arm moves a block between four stations from a typed sentence, and refuses what it can't do. **7,200 of 7,200 full runs pass.**
- **[House Fetch](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey/tree/main/projects/house-fetch)**: a wheeled robot in a two-bedroom house. Type "bring the red block from the kitchen" and it drives there, finds the block and brings it back. **5,700 of 5,700 search runs pass, even with slipping wheels.**

I built the robot side of all three. A teammate built the language planner that reads the instructions.

### Writing

- **[34 AI engineering notes](https://github.com/SEVT-Logistics-Private-Limited/My-AI-Engineering-Journey/tree/main/docs)**, from CPUs to Transformers, each with a diagram and a Python example you can run.

## What I work with

- **LLMs and agents:** Gemini, Azure OpenAI, Claude, Ollama, RAG, ChromaDB, pgvector, multi-agent orchestration
- **Machine learning:** PyTorch, Hugging Face, LoRA, quantisation-aware training, reinforcement learning
- **Robotics and vision:** PyBullet, MuJoCo, Gymnasium, OpenCV, RGB-D perception
- **Backend and cloud:** Python, SQL, TypeScript, FastAPI, PostgreSQL, Docker, GitHub Actions, Azure, AWS

## Experience

- **AI Forward Deployment Engineer**, Avintix Systems (January 2026 – present)
- **AWS Cloud Engineer**, Arcnas Software Solutions (July 2023 – December 2025)

Questions about a project? [Message me on LinkedIn](https://www.linkedin.com/in/rishik-uttej-sasanala-154091234) or [send an email](mailto:rishisasanala@gmail.com).
