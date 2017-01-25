Hello, You
```
(defvar *name* (read))

(defun hello-you (*name*)
    (format t "Hello ~a! ~%" *name*) ;;; Output to terminal
)

(setq *print-case* :capitalize) ;;; :upcase or :downcase could also be used

(hello-you *name*)
```
Fibonacci, From The Top
    
    (defvar numDiv 0)
    ;Helper function
    (defun numDivisors (number) "Get the number of divisors of a number"
     (setq numDiv 2)
     (loop for n from 2 to (/ number 2) do
     (if (= 0 (mod number n))
     (incf numDiv)))
     (return-from numDivisors numDiv))

    (defun main () "Main"
     (defvar fibTopNum 0)
     (defvar fibTopIter 0)
     (loop
      (incf fibTopIter)  "Increment the iterator"
    ;Get the next number
      (setq fibTopNum (+ fibTopNum fibTopIter))
     (print fibTopNum)
     (print (numDivisors fibTopNum))
     (terpri)
    ;First to have over one hundred divisors (is 73920)
     (when (> (numDivisors fibTopNum) 100)
     (return fibTopNum)))
     (print fibTopNum))

    (main)
        
