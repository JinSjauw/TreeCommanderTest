# Tree Commander
Custom Unity Editor tooling for authoring behavior trees via a nodegraph UI and coordinating multi-agent simulation behavior.

[![Watch the demo](https://img.youtube.com/vi/rIAZKKTyBO0/0.jpg)](https://www.youtube.com/watch?v=rIAZKKTyBO0)

- **Nodegraph UI:** Built a Unity Editor interface with GraphView package to visually create, connect, and organize behavior tree nodes.
- **Authoring/Runtime split:** Authoring time behavior tree/node assets get baked down into an contiguous array for better performance during runtime.
- **Behavior tree runtime:** Implemented C# tree evaluation and task/state execution for autonomous agents.
- **Multi-agent coordination:** Added a group coordination layer to distribute roles and synchronize behavior across agents.
