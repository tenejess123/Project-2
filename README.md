# Project-2
Snake game 
#include <stdio.h> #include <conio.h> #include <windows.h> #include <stdlib.h>

int height = 20, width = 40; int x, y, foodX, foodY; int score; int gameOver;

enum eDirection { STOP = 0, LEFT, RIGHT, UP, DOWN }; enum eDirection dir;

int tailX[100], tailY[100]; int nTail;

void Setup() { gameOver = 0; dir = STOP; x = width / 2; y = height / 2; foodX = rand() % (width - 2) + 1; foodY = rand() % (height - 2) + 1; score = 0; }

void Draw() { system("cls"); int i, j; for (i = 0; i < width + 2; i++) printf("#"); printf("\n");

for (i = 0; i < height; i++) {
    for (j = 0; j < width; j++) {
        if (j == 0)
