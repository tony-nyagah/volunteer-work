# 🇰🇪 Welcome to OpenInfra Kenya's Contribution Guide

This is a friendly guide to help you get started with contributing to OpenStack. We're excited to have you join the community.

---

## 🛠️ Part 1: Getting Your Setup Ready

First things first, let's get your accounts and tools set up. This is a one-time process that will prepare you for all your future contributions.

1.  **Create Your Accounts**: You'll need two key accounts.
    -   [OpenInfra Foundation Account](https://openinfra.dev/join)
    -   [Launchpad Account](https://launchpad.net/+login) (for bug tracking)
2.  **Sign the Contributor Agreement (ICLA)**: This is a legal requirement for all contributors.
    -   You can sign the [Individual Contributor License Agreement here](https://review.opendev.org/settings/agreements).
3.  **Set Up Git for OpenStack**:
    -   Make sure you have `git` and `git-review` installed.
    -   The [Gerrit Setup Guide](https://docs.openstack.org/contributors/common/setup-gerrit.html) has excellent instructions for connecting your machine to the code review system.

---

## ⚡ Part 2: Making Your First Contribution (The Quick Way)

Ready to jump right in? This is the fastest way to get a real contribution submitted. We'll find a small documentation issue and fix it.

1.  **Install `git-review`**:
    ```bash
    # Debian/Ubuntu
    sudo apt install git-review
    ```
2.  **Clone a Project**:
    -   We recommend starting with a beginner-friendly project like `horizon` (the dashboard UI).
    ```bash
    git clone https://opendev.org/openstack/horizon.git
    cd horizon
    ```
3.  **Create a Branch & Make a Change**:
    -   The easiest first contribution is often fixing a typo, improving a comment, or clarifying a sentence in the documentation.
    ```bash
    git checkout -b fix-doc-typo
    # Find a file and make a small edit
    ```
4.  **Commit and Submit for Review**:
    ```bash
    git commit -a -m "DOC: Fix a typo in contributing guide"
    git review
    ```
✅ And that's it! Your first patch is now on [Gerrit](https://review.opendev.org/) for others to review. Congratulations!

---

## 🧑🏾‍💻 Part 3: Finding a Project and a Task to Work On

OpenStack is huge, so it can be tricky to know where to start. You can contribute code, documentation, tests, and much more. Here’s how to find something that interests you.

-   **Explore Projects**: Use the [OpenStack Project Navigator](https://www.openstack.org/software/project-navigator/) to see what's out there.
-   **Find a Task**: The [Storyboard](https://storyboard.openstack.org/) is where teams track their work. You can look for tasks tagged as "low-hanging-fruit" or "good first issue."
-   **Our Recommended Starting Points**:
    -   `Documentation`: Every project has documentation, and improving it is one of the most valuable contributions you can make.
    -   `Horizon`: This is the web dashboard. It's a great place to work on UI/UX improvements.
    -   `OpenStackClient`: This is the command-line tool, perfect if you enjoy working on terminal applications.

---

## 📚 Part 4: Level Up with Tutorials & Resources

Once you're comfortable with the basics, these guides will help you go deeper and build your skills.

### 🚀 Hands-On Tutorials

-   **Set up DevStack (All-in-One)**
    -   **What it is**: A script to quickly build a complete OpenStack development environment in a single VM or server.
    -   **Use it for**: Testing changes and learning how the services interact.
    -   **Guide**: [DevStack Setup Guide](https://docs.openstack.org/devstack/latest/)

-   **Build a Multi-Node OpenStack Cloud from Scratch**
    -   **What it is**: A detailed tutorial on manually setting up a multi-node OpenStack cluster. This provides a deep understanding of how OpenStack components work together.
    -   **Use it for**: Gaining in-depth operational knowledge beyond a simple dev setup.
    -   **Guide**: [FreeCodeCamp OpenStack Tutorial](https://www.freecodecamp.org/news/openstack-tutorial-operate-your-own-private-cloud/)

### 🔗 Essential Links

| Resource | Description |
|---|---|
| [Official Contributor Guide](https://docs.openstack.org/contributors/) | The primary source for all contribution information. |
| [Gerrit Workflow](https://docs.openstack.org/contributors/code-and-documentation/using-gerrit.html) | How code gets reviewed and merged. |
| [OpenDev Git Repositories](https://opendev.org/) | Browse all project source code. |
| [OpenInfra YouTube](https://www.youtube.com/c/OpenStack) | Videos from community events and tutorials. |

---

## 🧑🏾‍🤝‍🧑🏾 Part 5: Join the Community

Contributing to open source is as much about people as it is about code. We encourage you to get involved, ask questions, and meet other contributors!

| Channel | Description | Link |
|---|---|---|
| 💬 **IRC/Matrix** | Real-time chat with contributors | [wiki.openstack.org/wiki/IRC](https://wiki.openstack.org/wiki/IRC) |
| 📬 **Mailing Lists** | Announcements & discussions | [lists.openstack.org](https://lists.openstack.org) |
| 🗓️ **Meetings** | Find team and SIG meetings | [wiki.openstack.org/wiki/Meetings](https://wiki.openstack.org/wiki/Meetings) |

---

## 💡 A Few Tips for Your Journey

Here is some friendly advice to keep in mind as you get started.

-   **Start small**. Seriously! Fixing a typo or clarifying a sentence is a perfect first contribution. It helps you learn the workflow without the pressure of writing complex code.
-   **Don't be afraid to ask questions**. Everyone was new once. The community is friendly and happy to help.
-   **Be patient with reviews**. Code reviews can take time, and you'll likely get feedback asking for changes. See it as a conversation to make your contribution better.
-   **Learn by observing**. A great way to learn is to follow other code reviews on Gerrit, especially in projects that interest you.

---

**Maintained by**: OpenInfra Kenya Volunteers
**License**: CC BY-SA 4.0
