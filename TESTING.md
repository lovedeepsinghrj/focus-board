# Manual testing

Open `index.html` in a browser. Use a throwaway task: tasks are stored in that browser's local storage.

1. Add a task with Enter. It should appear in the list.
2. Complete it. It should appear under Completed, not Active.
3. Reload. The task and completion state should persist.
4. Reopen the task and check that it appears under Active.
5. Delete the task and check that it disappears.
6. Try adding a blank task. The app should reject it.
