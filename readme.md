# Sudoku-Solver

## Algorithm Used : Backtracking algorithm.
## The rules to solve the puzzle are:

             User can fill empty cells with digits 1 to 9 once 
                     i)   in row 
                     ii)  in column
                     iii) in any 3x3 board  
- **GetPuzzle**: When the user clicks on this button, gets a puzzle to be solved.
  
  Arguments -
        easy, medium, hard or random
         
- **SolvePuzzle**: When the user clicks on the button, the puzzle gets solved.
## C++ Implementation for SolvePuzzle
**Let's first try to code our logic to solve the puzzle using backtracking algorithm in C++ programming language.**

#include <iostream>
using namespace std;

const int N = 9;

// Function to print the Sudoku grid
void printGrid(int grid[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            cout << grid[i][j] << " ";
        }
        cout << endl;
    }
}

// Check if placing num is safe
bool isSafe(int grid[N][N], int row, int col, int num) {

    // Check row
    for (int x = 0; x < N; x++) {
        if (grid[row][x] == num)
            return false;
    }

    // Check column
    for (int x = 0; x < N; x++) {
        if (grid[x][col] == num)
            return false;
    }

    // Check 3x3 subgrid
    int startRow = row - row % 3;
    int startCol = col - col % 3;

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            if (grid[startRow + i][startCol + j] == num)
                return false;
        }
    }

    return true;
}

// Solve Sudoku using Backtracking
bool solveSudoku(int grid[N][N]) {

    int row = -1, col = -1;
    bool empty = false;

    // Find an empty cell
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            if (grid[i][j] == 0) {
                row = i;
                col = j;
                empty = true;
                break;
            }
        }
        if (empty)
            break;
    }

    // No empty cell means puzzle solved
    if (!empty)
        return true;

    // Try numbers 1 to 9
    for (int num = 1; num <= 9; num++) {

        if (isSafe(grid, row, col, num)) {

            grid[row][col] = num;

            if (solveSudoku(grid))
                return true;

            // Backtrack
            grid[row][col] = 0;
        }
    }

    return false;
}

int main() {

    int grid[N][N] = {
        {3,0,6,5,0,8,4,0,0},
        {5,2,0,0,0,0,0,0,0},
        {0,8,7,0,0,0,0,3,1},
        {0,0,3,0,1,0,0,8,0},
        {9,0,0,8,6,3,0,0,5},
        {0,5,0,0,9,0,6,0,0},
        {1,3,0,0,0,0,2,5,0},
        {0,0,0,0,0,0,0,7,4},
        {0,0,5,2,0,6,3,0,0}
    };

    cout << "Original Sudoku:\n";
    printGrid(grid);

    if (solveSudoku(grid)) {
        cout << "\nSolved Sudoku:\n";
        printGrid(grid);
    } else {
        cout << "\nNo solution exists." << endl;
    }

    return 0;
}

# The final screenshots of the website