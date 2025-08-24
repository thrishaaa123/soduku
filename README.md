import tkinter as tk
from tkinter import ttk, messagebox
# ===================== SUDOKU SOLVER LOGIC =====================
def is_valid(board, row, col, num):
    for x in range(9):
        if board[row][x] == num or board[x][col] == num:
            return False
    start_row, start_col = 3 * (row // 3), 3 * (col // 3)
    for i in range(start_row, start_row + 3):
        for j in range(start_col, start_col + 3):
            if board[i][j] == num:
                return False
    return True

def solve(board):
    for row in range(9):
        for col in range(9):
            if board[row][col] == 0:
                for num in range(1, 10):
                    if is_valid(board, row, col, num):
                        board[row][col] = num
                        if solve(board):
                            return True
                        board[row][col] = 0
                return False
    return True

# ===================== PUZZLES =====================
puzzles = {
    "Easy": [
        [5, 3, 0, 0, 7, 0, 0, 0, 0],
        [6, 0, 0, 1, 9, 5, 0, 0, 0],
        [0, 9, 8, 0, 0, 0, 0, 6, 0],
        [8, 0, 0, 0, 6, 0, 0, 0, 3],
        [4, 0, 0, 8, 0, 3, 0, 0, 1],
        [7, 0, 0, 0, 2, 0, 0, 0, 6],
        [0, 6, 0, 0, 0, 0, 2, 8, 0],
        [0, 0, 0, 4, 1, 9, 0, 0, 5],
        [0, 0, 0, 0, 8, 0, 0, 7, 9]
    ],
    "Medium": [
        [0, 0, 0, 0, 6, 0, 0, 0, 0],
        [0, 0, 0, 1, 0, 9, 0, 0, 0],
        [3, 0, 0, 0, 0, 0, 6, 0, 0],
        [0, 0, 1, 0, 0, 0, 0, 8, 0],
        [0, 0, 0, 8, 0, 3, 0, 0, 0],
        [0, 6, 0, 0, 0, 0, 4, 0, 0],
        [0, 0, 6, 0, 0, 0, 0, 0, 2],
        [0, 0, 0, 4, 0, 7, 0, 0, 0],
        [0, 0, 0, 0, 9, 0, 0, 0, 0]
    ],
    "Hard": [
        [0, 0, 0, 0, 0, 0, 8, 0, 5],
        [0, 0, 0, 0, 0, 9, 0, 0, 0],
        [0, 0, 3, 0, 0, 0, 0, 9, 0],
        [0, 0, 0, 7, 0, 0, 0, 0, 0],
        [0, 0, 0, 0, 4, 0, 0, 0, 0],
        [0, 0, 0, 0, 0, 2, 0, 0, 0],
        [0, 8, 0, 0, 0, 0, 1, 0, 0],
        [0, 0, 0, 6, 0, 0, 0, 0, 0],
        [2, 0, 9, 0, 0, 0, 0, 0, 0]
    ]
}

# ===================== FUNCTIONS =====================
def load_puzzle():
    level = difficulty.get()
    board = puzzles[level]
    for i in range(9):
        for j in range(9):
            entries[i][j].delete(0, tk.END)
            if board[i][j] != 0:
                entries[i][j].insert(0, str(board[i][j]))

def solve_puzzle():
    board = []
    for i in range(9):
        row = []
        for j in range(9):
            val = entries[i][j].get()
            row.append(int(val) if val.isdigit() else 0)
        board.append(row)

    if solve(board):
        for i in range(9):
            for j in range(9):
                entries[i][j].delete(0, tk.END)
                entries[i][j].insert(0, str(board[i][j]))
    else:
        messagebox.showinfo("Sudoku Solver", "No solution exists!")

# ===================== GUI =====================
root = tk.Tk()
root.title("Sudoku Solver")

difficulty = tk.StringVar()
difficulty.set("Easy")

# Dropdown menu
ttk.Label(root, text="Select Difficulty:", font=("Arial", 12)).grid(row=0, column=0, columnspan=3, pady=5)
ttk.OptionMenu(root, difficulty, "Easy", "Easy", "Medium", "Hard").grid(row=0, column=3, columnspan=3)

# Sudoku grid
entries = []
for i in range(9):
    row_entries = []
    for j in range(9):
        e = tk.Entry(root, width=2, font=('Arial', 18), justify='center')
        e.grid(row=i+1, column=j, padx=5, pady=5)
        row_entries.append(e)
    entries.append(row_entries)

# Buttons
load_button = tk.Button(root, text="Load Puzzle", command=load_puzzle, font=('Arial', 14))
load_button.grid(row=10, column=0, columnspan=4, pady=10)

solve_button = tk.Button(root, text="Solve", command=solve_puzzle, font=('Arial', 14))
solve_button.grid(row=10, column=5, columnspan=4, pady=10)

root.mainloop()
