# Recognizing-Machine
A machine that recognizes previously encountered meanings.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Is this familiar to you, machine?" \
  | uvx recognizing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install recognizing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
recognizing-machine -a multilogue.txt
```
Or:
```bash
recognizing-machine multilogue.txt > response.txt
```
Or:
```bash
recognizing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import recognizing_machine
```
