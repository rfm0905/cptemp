# Overengineered Function to Copy Homework Templates 

I was bored and did way tm just cause I was too lazy to copy my homework templates manually, so this is a CLI utility that takes in your target directories and does it for you. There's already a `--help` option, and you can `fzf`   search too if you want. It has Nord theming too! The screenshots explain themselves. 

The default and tempdirs are hard-coded, if someone acc uses this make it use environment variables yourself. Note this will overwrite the exiting files / directory in the targets, but it also autocreates them if they don't exist. Defaults to cwd if no target is specified. Use `-a` if you want to copy contents direclty, without renaming to the target name.  

<img width="1269" height="319" alt="image" src="https://github.com/user-attachments/assets/3ad8bccb-a300-4914-a1e6-4e231f016c03" />

<br/>
<br/>

<img width="762" height="392" alt="Screenshot 2026-02-16 at 7 33 41 PM" src="https://github.com/user-attachments/assets/a2c8534c-da1e-4baf-b6e5-f4aa8a875776" />


(fzf is really needed for my two templates here) 

### Hiding stuff from `-f`

Drop a `.cptempignore` in a template directory to hide entries from the fuzzy picker. One glob per line, matched against entry names; `#` comments, trailing `/` = dirs only, leading `!` re-includes (last match wins). Only affects `-f`; `-t` with an explicit name/path still works on ignored entries.

```
.*
drafts/
*.py
```
