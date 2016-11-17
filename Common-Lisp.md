```
(defvar *name* (read))

(defun hello-you (*name*)
    (format t "Hello ~a! ~%" *name*) ;;; Output to terminal
)

(setq *print-case* :capitalize) ;;; :upcase or :downcase could also be used

(hello-you *name*)
```