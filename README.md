
# Chat-rs

- Desktop chat in full Rust
  - [langchain-rs](./langchain-rust/) forked
  - [async-openai](./async-openai/) forked
  - [icebreaker](./icebreaker/) forked to add online models
    - A local AI chat app powered by 🦀 Rust, 🧊 iced, 🤗 Hugging Face, and 🦙 llama.cpp
  - [rcu_cell](./rcu_cell/) forked 
    - lockless rcu cell implementation that can be used safely in multithread context
- Fully customizable, *you code*, as opposed to no code. 

![](./image.png)


The no-code idea is a failure, ending up complicating the problems because inevitably everythng we do is coding, every input is a kind of code. 

Why not just code better, with the tools we already have instead of janky UI that never gets finished. 

Here the LLM workflow at your discetion, with interface in Iced, serving as the framework. 

No more vendor-shipped ideas like 'agents', 'workflows', just you, and the API.

No packaging, wrapping, encapsulation, all details are exposed to you, the power user.

Maximally compatible with all LLM providers. Liberty. 

I implemented the support for NanoGPT for starters. This is not an endorsement however.