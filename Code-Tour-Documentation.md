# Welcome to the CodeTour wiki!

# CodeTour an IntelliJ Plugin

CodeTour is an IntelliJ Plugin developed in the context of my MSc Thesis. University of Macedonia, Greece.

## :wrench: Plugin Info :electric_plug:

![Build](https://github.com/LefterisXris/CodeTour/workflows/Build/badge.svg)
[![Version](https://img.shields.io/jetbrains/plugin/v/19227-codetour.svg)](https://plugins.jetbrains.com/plugin/19227-codetour)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/19227-codetour.svg)](https://plugins.jetbrains.com/plugin/19227-codetour)
[![Rating](https://img.shields.io/jetbrains/plugin/r/rating/19227-codetour.svg)](https://plugins.jetbrains.com/plugin/19227-codetour)

## Vision

👉 Vision: A tool that stands as a Virtual guide for a new member able to navigate him throughout the code,
demonstrating important code parts or features, based on the instructions (configuration) that an experienced project
member has already provided. Think of it, like a tutorial-wizard that presents the code with extra info, comments,
images and maybe voice as well. Adding instructions is as simple as adding a new breakpoint, and the tool is able to
auto-adjust, so that on code changes, the instructions (steps) remain valid. Instructions can also be under version
control, for maintainability.


[CodeTour](https://github.com/LefterisXris/CodeTour) is an Intellij plugin, which allows you to record and play back
guided walkthroughs of your codebases. It's like a table of contents, that can make it easier to onboard (or re-board!)
to a new project/feature area, visualize bug reports, or understand the context of a code review/PR change. A **Code
Tour** is simply a series of interactive **Steps**, each of which are associated with a specific file/line, and include
a description of the respective code. This allows developers to clone a repo, and then immediately start learning it,
without needing to refer to rely on help from others. Tours can be version controlled into a repo, to enable sharing
with other contributors.

To use the Code Tour tool window, select <kbd>View</kbd> > <kbd>Tool Windows</kbd> > <kbd>Tours Navigation</kbd>.

Features:

- Create new Tours and Steps easily through Editor's Gutter context menu (similar to adding breakpoints) <kbd>Right
  Click on gutter</kbd> > <kbd>Add Tour Step</kbd>
- Markdown and HTML support for Step's description
- Customizable (location, size, font etc) popup window for Step's description
- Tree-like view of Tours and their Steps on a Tool Window
- Code Navigation with single click (on Steps available on Tours Tree)
- Shortcuts for Navigating on Previous (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Q</kbd>) and Next (<kbd>Ctrl</kbd>+<kbd>
  Alt</kbd>+<kbd>W</kbd>) Steps

Ideal for:

- Code Reviews *-- e.g. Walkthrough the context of a Pull Request*
- Feature documentation *-- e.g. How a feature's workflow is depicted on the code*
- Visualize bugs *-- e.g. follow a scenario that led to an error/bug/issue*
- Onboard or re-board to a project *-- Start learning the project through the interactive Tour Steps, without relying on
  help from others*

Feel free to **suggest** features, **request** changes and **report** issues on CodeTour
repo https://github.com/LefterisXris/CodeTour/discussions

## Installation

- Using IDE built-in plugin system:

  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "CodeTour"</kbd> >
  <kbd>Install Plugin</kbd>

- Manually:

  Download the [latest release](https://github.com/LefterisXris/CodeTour/releases/latest) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

## Demos

### Plugin Main

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/01-plugin-main.png)

### Tools Menu & Shortcuts

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/02-shortcuts-tools-menu.png)

### Tour Context Menu

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/03-tour-context-menu.png)

### Step Context Menu

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/04-step-context-menu.png)

### Step Editor

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/05-step-editor.png)

### Open Tool Window

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/01-tool-window-open.gif)

### Create New Tour

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/02-create-new-tour.gif)

### Create New Step

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/03-create-new-step.gif)

### Step Context Menu

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/04-step-context-menu.gif)

### Navigation

![CodeTour Demo](https://github.com/LefterisXris/CodeTour/blob/main/assets/05-step-navigation.gif)
