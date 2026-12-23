# 🖨️ topopt - Lighter Printable Parts, Made Simple

[![Download topopt](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20topopt%20for%20Windows-blueviolet?style=for-the-badge&logo=github)](https://github.com/ohpsca/topopt/releases)

topopt takes a 3D model you already have, removes the material you do not need, and hands you back a lighter STL file that is still strong enough to print. It runs as an MCP server, which is a small helper service that AI assistants such as Claude, Codex, and Cursor can talk to. You describe what you want in plain language, and the AI assistant does the heavy math for you.

If you have ever opened a slicer and thought "this part is heavier and slower to print than it needs to be," this is the tool for that.

---

## 🧭 What Is topopt?

When engineers design parts for 3D printing, they often start with a solid block of material. Only a fraction of that block actually carries load — the rest is dead weight that costs you filament, print time, and strength where it matters least.

Topology optimization is the process of figuring out where the material should stay and where it can safely go. It uses a technique called the finite element method, which divides a shape into thousands of tiny pieces and calculates how forces travel through them. The result is an organic, bone-like shape: elegant, strong, and much lighter than the original.

topopt packages that whole process so you do not have to run a simulation program, read engineering papers, or click through a complicated interface. You load a region in, and you get a lighter printable STL out.

---

## ✨ What You Can Do With It

- **Slim down existing models.** Feed in a bulky bracket, knob, or phone stand and get back a version with the excess material carved away.
- **Keep the important parts.** Define the regions that must stay solid — screw holes, mounting faces, mating surfaces — and topology optimization works around them.
- **Print faster and cheaper.** Less material means shorter print times, lower filament costs, and fewer supports.
- **Let your AI assistant drive.** Because topopt runs as an MCP server, Claude, Codex, Cursor, and other AI agents can call it directly. You ask for a lighter part; the assistant handles the rest.
- **Experiment without CAD skills.** You do not need to be a designer. A rough STL plus a sentence describing the load is often enough to get a useful result.
- **Iterate quickly.** Run the same model several times with different settings and compare the outputs side by side.

---

## 🚀 Getting Started on Windows

Follow these steps in order. You do not need any programming experience.

### Step 1 — Visit the download page

[![Download topopt](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Get%20topopt%20here-orange?style=for-the-badge&logo=github)](https://github.com/ohpsca/topopt/releases)

Visit this link to download the application.

The link takes you to the releases page, where every published version of topopt is listed. The newest version appears at the top.

### Step 2 — Choose the newest release

On the releases page, look for the entry at the top of the list. That is the most recent version and the one you want. Older entries below it are kept for reference and are not usually needed.

### Step 3 — Download the files attached to that release

Each release entry has a section listing the files that belong to it. Download the files shown there into a single folder on your computer — for example, a folder named topopt on your Desktop. Keeping everything in one place makes the next steps much easier.

If your browser asks whether you trust the download, confirm it. Files downloaded from the releases page are the official ones published by the project.

### Step 4 — Extract anything that arrives compressed

If the file you downloaded arrives as a compressed bundle, right-click it and choose Extract All, then confirm the destination folder. Windows will unpack everything into a regular folder you can open.

### Step 5 — Open the folder and follow the instructions inside

Inside the extracted folder you will find the project files along with a README that describes how to start topopt on your machine. Open that file first. It contains the exact commands for this version, which may change slightly between releases.

### Step 6 — Connect topopt to your AI assistant

Because topopt is an MCP server, the last step is telling your AI assistant how to reach it. Claude, Codex, Cursor, and other agent tools each have a settings area where MCP servers are registered. Point that settings entry at topopt and restart your assistant. Once connected, the assistant can call topopt on your behalf.

---

## 💬 How It Works in Practice

Here is what a typical session looks like, in plain terms:

1. You open your AI assistant and describe the task. Something like: "Take this STL, keep the four mounting holes solid, and reduce the weight by about half."
2. Your assistant passes that request to topopt through the MCP connection.
3. topopt breaks the model into small elements, calculates where the forces flow, and removes material that is not carrying significant load.
4. You get a new STL file back. Open it in your slicer to check the result, then scale or orient it as you normally would.
5. Print it. The part should feel lighter in the hand and print faster than the original.

Because the AI assistant handles the dialogue, you never have to memorize commands. If a result is too aggressive, say so, and ask for less material to be removed.

---

## 📋 What You Will Need

- A Windows computer with a stable internet connection.
- A 3D printer or access to a printing service, since the point of topopt is producing printable parts.
- An STL file to work from. Anything you have designed, downloaded, or scanned works.
- One of the supported AI assistants — Claude, Codex, Cursor, or another tool that speaks the Model Context Protocol.
- A slicer program such as Cura, PrusaSlicer, or Bambu Studio for preparing the final STL for printing.

None of these require special hardware. A typical modern laptop is enough.

---

## 🧩 Tips for Better Results

- **Start with a strong, simple model.** Topology optimization works best on parts with clear loads. A bracket with one mounting face is easier than a tangled decorative piece.
- **Mark your keep-out zones.** Bolt holes, bearing seats, and faces that touch other parts should be protected. Tell your assistant which regions must not change.
- **Optimize in stages.** Ask for a modest reduction first — say thirty percent — and check the print. Then push further once you see how the shape behaves.
- **Orient for printing.** Carved-out shapes often need support material. Rotate the part in your slicer to reduce overhangs before you print.
- **Do not skip the dry run.** Slice the file and preview the toolpath before committing filament.

---

## 🎯 Who This Is For

- **Makers** who want lighter prints without learning simulation software.
- **Small businesses** shaving material costs off production runs.
- **Students and hobbyists** curious about generative design.
- **Engineers** who want a quick first pass before committing to a full CAD workflow.
- **Anyone using an AI assistant** who wants to add real engineering capability to it.

---

## 🔧 Common Questions

**Do I need to know how to code?** No. The AI assistant you already use handles the interaction with topopt.

**Will the result still be printable?** Yes. The output is a standard STL file, the same format your slicer already accepts.

**Can topopt change my original file?** No. Always work on a copy, and keep your original model safe.

**What if my part comes out too thin?** Ask for a gentler reduction, or add a minimum thickness instruction when you describe the task.

**Does it work with any 3D printer?** It produces STL files, so any printer your slicer supports will work.

**Where do I get the newest version?** Visit the releases page linked at the top of this document.

---

## 🛠️ Built With

Python, the finite element method, and the Model Context Protocol — a standard way for AI assistants to call external tools. The project is open and welcomes contributions, issues, and ideas from anyone working in additive manufacturing, generative design, or AI agent tooling.

---

## 📄 License

See the repository for the current license terms.

Keywords: 3d-printing, additive-manufacturing, ai, ai-agents, claude-code, claude-code-plugins, finite-element-method, generative-design, mcp, mcp-server, model-context-protocol, python, stl, topology-optimization