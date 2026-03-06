# Building Your First AI Agent: A Step-by-Step Tutorial

Welcome! In this tutorial, we'''ll walk through the process of building a simple AI agent, right here in this workspace. We'''ll start with the most basic form of an agent and gradually add capabilities, moving from simple perception and action to tool use and even a simulated "brain" that can understand natural language.

Our journey will be broken down into three main steps:

1.  **The Simplest Agent:** We'''ll create an agent that can perceive its environment (by reading a file) and act upon it (by writing to another file).
2.  **Giving the Agent "Tools":** We'''ll give our agent a set of tools it can use to perform tasks, like getting the current time or listing files.
3.  **Giving the Agent a "Brain":** We'''ll simulate a Large Language Model (LLM) to give our agent the ability to understand natural language and choose the right tool for a given instruction.

Let'''s get started!

---

## Step 1: The Simplest Agent (Perception & Action)

At its core, an agent does two things: it **perceives** its environment and it **acts** on its environment.

We'''ll start by creating a simple Python script, `agent.py`, that will be our agent. Its perception will be reading the content of a file named `hello_agent.txt`.

First, let'''s create the `hello_agent.txt` file with a simple message.

```bash
# In a terminal, you would run:
# echo "Hello, Agent!" > hello_agent.txt
```

Next, here is the first version of our `agent.py`. It reads the content from `hello_agent.txt` and then writes a response to a new file, `agent_response.txt`.

```python
# agent.py (Version 1)

def read_file_agent(file_name):
  """An agent that reads the content of a file."""
  try:
    with open(file_name, 'r') as f:
      content = f.read()
    print(f"Agent read from file: {file_name}")
    return content
  except Exception as e:
    print(f"Agent failed to read file: {e}")
    return None

def write_file_agent(file_name, content):
  """An agent that writes content to a file."""
  try:
    with open(file_name, 'w') as f:
      f.write(content)
    print(f"Agent wrote to file: {file_name}")
  except Exception as e:
    print(f"Agent failed to write to file: {e}")

if __name__ == "__main__":
  # The agent perceives its environment by reading a file
  perception = read_file_agent("hello_agent.txt")

  if perception:
    # The agent acts on its environment by writing to a file
    response = f"The agent perceived '{perception}' and is now acting."
    write_file_agent("agent_response.txt", response)
```

When we run this script (`python3 agent.py`), the agent reads "Hello, Agent!" and writes the following to `agent_response.txt`:

```
The agent perceived 'Hello, Agent!' and is now acting.
```

And that'''s it! We have a basic agent that can perceive and act. Now, let'''s make it more useful.

---

## Step 2: Giving the Agent "Tools"

To make our agent more powerful, we can give it "tools"—functions it can call to perform specific tasks. Let'''s create two tools:

1.  `get_current_time_tool()`: To get the current date and time.
2.  `list_files_tool()`: To list the files in the current directory.

We'''ll also introduce an `agent_instructions.txt` file. The agent will read this file to know which tool to use. This is a step up from just reading a static message.

Here is the updated `agent.py` with tools:

```python
# agent.py (Version 2)
import os
import datetime
from zoneinfo import ZoneInfo

eastern_tz = ZoneInfo('US/Eastern')

def read_file_agent(file_name):
  # ... (same as before)

def write_file_agent(file_name, content):
  # ... (same as before)

def get_current_time_tool():
  """A tool that gets the current time."""
  return datetime.datetime.now(tz=eastern_tz).strftime("%B %d, %Y at %H:%M")

def list_files_tool():
  """A tool that lists files in the current directory."""
  return os.listdir('.')

if __name__ == "__main__":
  instruction = read_file_agent("agent_instructions.txt")

  if instruction:
    tool_output = None
    if instruction.strip().lower() == "time":
      tool_output = get_current_time_tool()
    elif instruction.strip().lower() == "files":
      tool_output = list_files_tool()
    else:
      tool_output = "Unknown instruction"

    response = f"The agent received the instruction '{instruction}' and produced the following output:\n{tool_output}"
    write_file_agent("agent_response.txt", response)

```

Now, if `agent_instructions.txt` contains the word `time`, the agent will run the time tool. If it contains `files`, it will list the files. This is a big improvement!

---

## Step 3: Giving the Agent a "Brain"

Our current agent is great, but it'''s rigid. It only understands exact one-word commands. What if we wanted to say, "What time is it?" This is where a Large Language Model (LLM) comes in.

We'''ll simulate an LLM with a Python function called `llm_agent`. This function will look for keywords in a natural language instruction to decide which tool to use. This is a crucial step towards building a truly intelligent agent.

Here is our final `agent.py`:

```python
# agent.py (Final Version)
import os
import datetime
from zoneinfo import ZoneInfo

# ... (file reading and tool functions are the same)

# This is our mock LLM. It's a simple function that looks for keywords.
def llm_agent(instruction):
  """A simple LLM agent that decides which tool to use."""
  instruction = instruction.strip().lower()
  if "time" in instruction:
    return "get_current_time_tool"
  elif "files" in instruction or "list" in instruction:
    return "list_files_tool"
  else:
    return "unknown"

if __name__ == "__main__":
  instruction = read_file_agent("agent_instructions.txt")

  if instruction:
    # The agent uses the LLM to decide which tool to use
    tool_to_use = llm_agent(instruction)

    tool_output = None
    if tool_to_use == "get_current_time_tool":
      tool_output = get_current_time_tool()
    elif tool_to_use == "list_files_tool":
      tool_output = list_files_tool()
    else:
      tool_output = f"I don't know how to: {instruction}"

    response = f"The agent received the instruction '{instruction}' and produced the following output:\n{tool_output}"
    write_file_agent("agent_response.txt", response)
```

Now, if we put "Could you please list the files?" into `agent_instructions.txt`, our `llm_agent` will identify the word "files" and choose the `list_files_tool`. The agent correctly interprets the natural language instruction!

---

## Conclusion & Next Steps

Congratulations! You have successfully built a simple AI agent. We have seen how an agent can:

-   **Perceive** its environment (read files).
-   **Act** upon its environment (write files).
-   **Use tools** to perform specific tasks.
-   Use a **"brain"** (a mock LLM) to understand natural language.

**The next logical step would be to replace our mock `llm_agent` with a real LLM from a provider like Google Gemini or OpenAI.** This would involve getting an API key and using their library to make a call, but the fundamental structure you'''ve built here is exactly what you would need.

We hope this has been an engaging and educational journey into the world of AI agents! Happy building!
