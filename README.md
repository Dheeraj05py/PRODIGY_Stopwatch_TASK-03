# PRODIGY_Stopwatch_TASK-03
The python code is here make an stopwatch .
import tkinter as tk

running = False
elapsed_time = 0

def update_time():
    global elapsed_time
    if running:
        elapsed_time += 10
        minutes = elapsed_time // 60000
        seconds = (elapsed_time // 1000) % 60
        milliseconds = (elapsed_time % 1000) // 10

        time_label.config(text=f"{minutes:02}:{seconds:02}:{milliseconds:02}")
        root.after(10, update_time)

def start():
    global running
    if not running:
        running = True
        update_time()

def pause():
    global running
    running = False

def reset():
    global running, elapsed_time
    running = False
    elapsed_time = 0
    time_label.config(text="00:00:00")

root = tk.Tk()
root.title("Stopwatch")
root.geometry("300x200")

time_label = tk.Label(root, text="00:00:00", font=("Arial", 30))
time_label.pack(pady=20)

start_btn = tk.Button(root, text="Start", command=start, width=10)
start_btn.pack()

pause_btn = tk.Button(root, text="Pause", command=pause, width=10)
pause_btn.pack(pady=5)

reset_btn = tk.Button(root, text="Reset", command=reset, width=10)
reset_btn.pack()

root.mainloop()[stopwatch.py](https://github.com/user-attachments/files/26697091/stopwatch.py)
