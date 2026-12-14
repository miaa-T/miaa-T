# Mahdia Toubal

Final-year MSc student in Data and Intelligence for Smart Systems at Université Claude Bernard Lyon 1, with an engineering degree in computer science from ESI Algiers. I'm most interested in LLMs, retrieval, and agents that take decisions, and in the systems work needed to run them on real hardware.

**Looking for a 6-month AI/ML internship starting early March 2027.** [Portfolio](https://miaa-t.github.io) · [LinkedIn](https://www.linkedin.com/in/mahdia-toubal/)

## Experience and education

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/rub.png" width="150" alt="Ruhr University Bochum"><br>
      <b>Ruhr University Bochum</b><br>
      <sub>Master's thesis research (ESI degree),<br>RL on edge hardware<br>March–August 2026</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/turalabs.png" width="150" alt="TuraLabs with Qamia"><br>
      <b>TuraLabs with Qamia</b><br>
      <sub>Freelance AI developer, multi-agent LLM platform<br>June–September 2025</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/nyuad.png" width="150" alt="NYU Abu Dhabi"><br>
      <b>NYU Abu Dhabi</b><br>
      <sub>Deep learning research intern<br>July–October 2024</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/lyon1.png" width="150" alt="Université Claude Bernard Lyon 1"><br>
      <b>Université Lyon 1</b><br>
      <sub>MSc, Data and Intelligence for Smart Systems<br>2026–2027</sub>
    </td>
    <td align="center">
      <img src="assets/esi.png" width="150" alt="ESI Algiers"><br>
      <b>ESI Algiers</b><br>
      <sub>Engineering degree in computer science<br>2020–2026</sub>
    </td>
    <td align="center">
      <img src="assets/ballstate.png" width="150" alt="Ball State University"><br>
      <b>Ball State University</b><br>
      <sub>Global UGRAD exchange, AI and databases<br>Spring 2024</sub>
    </td>
  </tr>
</table>

## Selected work

**[RL-based service orchestration on edge hardware](https://github.com/miaa-T/rl-edge-orchestration)**
Master's thesis for my engineering degree at ESI Algiers, carried out at Ruhr University Bochum. A masked PPO policy decides where inference services run on a Kubernetes cluster of Jetson boards, which model variant each one uses, and when to migrate. I trained it in a simulator calibrated on the boards and evaluated it on the physical cluster. The code is private to the lab, so the repo covers the design and results.

**[Where does forgetting live?](https://github.com/miaa-T/MLTA)**
Team project of three. We fine-tune Qwen2.5-1.5B on medical QA with LoRA, measure how much general ability it loses, and test replay, model merging and RAG as fixes. We also look at which layers change the most.

**[NYC taxi demand with Spark](https://github.com/miaa-T/nyc-taxi-volume)**
In progress. Batch analysis of 119 million yellow-taxi trips (2022–2024) with PySpark and Spark SQL, then a streaming extension that replays pickups through Kafka into Spark Structured Streaming. Packaged with Docker.

**[Federated learning over gRPC](https://github.com/miaa-T/Minimal-Federated-Learning-Framework-Using-gRPC)**
Team project in which I wrote most of the code. Two hospitals train one model without sharing patient data: the coordinator, an event journal and the participants are separate gRPC services in Python and Node.js, with FedAvg aggregation. The journal lets a crashed coordinator pick up the same job where it stopped.

**[Research council](https://github.com/miaa-T/LLMsChat)** and **[multi-agent code workspace](https://github.com/miaa-T/EXPLLMS)**
Two apps built on the Claude API. In the first, several personas debate a research question and end with an experiment plan. In the second, role-based agents propose code into a shared editor, with git versioning and generated tests.

## Tools

<img src="assets/tools.svg" alt="Python, PyTorch, TensorFlow, scikit-learn, Hugging Face, OpenCV, LangChain, Claude API, pandas, NumPy, Spark, Kafka, PostgreSQL, MongoDB, Jupyter, R, Docker, Kubernetes, Prometheus, NVIDIA Jetson, AWS, FastAPI, Linux, Git">

Also: Stable-Baselines3, PEFT/LoRA, LangGraph, FAISS, Spark Structured Streaming, TypeScript and React.
