Here it is a code that can be used to automatically display/hide debug windows.

```elisp

(defun my/window-visible (b-name)
  "Return whether B-NAME is visible."
  (-> (-compose 'buffer-name 'window-buffer)
      (-map (window-list))
      (-contains? b-name)))

(defun my/show-debug-windows (session)
  "Show debug windows."

  (let ((lsp--cur-workspace (dap--debug-session-workspace session)))
    (save-excursion
      ;; display locals
      (unless (my/window-visible dap-ui--locals-buffer)
        (dap-ui-locals))
      ;; display sessions
      (unless (my/window-visible dap-ui--sessions-buffer)
        (dap-ui-sessions)))))

(add-hook 'dap-stopped-hook 'my/show-debug-windows)

(defun my/hide-debug-windows (session)
  "Hide debug windows when all debug sessions are dead."
  (unless (->> session
               dap--debug-session-workspace
               dap--get-sessions
               (-filter 'dap--session-running)
               first)
    (kill-buffer dap-ui--sessions-buffer)
    (kill-buffer dap-ui--locals-buffer)))

(add-hook 'dap-terminated-hook 'my/hide-debug-windows)
```