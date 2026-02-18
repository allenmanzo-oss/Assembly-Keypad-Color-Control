# Assembly-Keypad-Color-Control
 Assembly language program where numeric keys (1–9) trigger different color outputs based on user input.

 .model small
.stack 100h
.data
    message db 'Enter any digit(0-9) then press ENTER:','$'        ; Message to prompt user input
    exitMessage db 'Double press ENTER to exit program.','$'       ; Exit message
.code
main:
    mov bl,00             ; Initialize bl register to 0 (used for input storage)
    mov ch,00             ; Initialize ch register to 0 (used for cursor positioning)

    ; Call background color functions for digits 0-9
    call bg0              ; Set background for digit 0
    call bg1              ; Set background for digit 1
    call bg2              ; Set background for digit 2
    call bg3              ; Set background for digit 3
    call bg4              ; Set background for digit 4
    call bg5              ; Set background for digit 5
    call bg6              ; Set background for digit 6
    call bg7              ; Set background for digit 7
    call bg8              ; Set background for digit 8
    call bg9              ; Set background for digit 9

    ; Call number functions for digits 0-9
    call number_0
    call number_1
    call number_2
    call number_3
    call number_4
    call number_5
    call number_6
    call number_7
    call number_8
    call number_9

    call displayLocation   ; Set cursor position for displaying message
    call displayMessage    ; Display the input prompt message
    call quitLocation      ; Set cursor position for quit message
    call quitMsg           ; Display the quit message
    call inputLocation      ; Set cursor position for user input
    call input             ; Handle user input

displayLocation:        
    mov ah,02h            ; Function to set cursor position
    mov ch,00d            ; Row number (0)
    mov cl,01d            ; Column number (1)
    mov dh,00d            ; Unused (set to 0)
    mov dl,01d            ; Unused (set to 1)
    int 10h               ; BIOS interrupt to set cursor position
    ret

quitLocation:
    mov ah,02h            ; Function to set cursor position
    mov ch,24d            ; Row number (24)
    mov cl,21d            ; Column number (21)
    mov dh,24d            ; Unused (set to 24)
    mov dl,21d            ; Unused (set to 21)
    int 10h               ; BIOS interrupt to set cursor position
    ret

quitMsg:
    mov ax,@data          ; Load data segment address
    mov ds,ax             ; Set data segment
    lea dx,exitMessage    ; Load address of exit message
    mov ah,09h            ; Function to display string
    int 21h               ; DOS interrupt to display message
    ret

inputLocation:
    mov ah,02h            ; Function to set cursor position
    mov ch,0d             ; Row number (13)
    mov cl,39d            ; Column number (39)
    mov dh,0d             ; Unused (set to 0)
    mov dl,39d            ; Unused (set to 39)
    int 10h               ; BIOS interrupt to set cursor position
    ret

displayMessage:
    mov ax,@data          ; Load data segment address
    mov ds,ax             ; Set data segment
    lea dx,message         ; Load address of prompt message
    mov ah,09h            ; Function to display string
    int 21h               ; DOS interrupt to display message
    ret

input:
    mov ah,01h            ; Function to read character from standard input
    int 21h               ; DOS interrupt to read character
    mov bl,al             ; Store character in bl for further processing
    mov ah,08h            ; Function to read character (echo)
    int 21h               ; DOS interrupt to echo character
    mov ch,al             ; Move character to ch for comparison
    cmp ch,0Dh            ; Compare character with carriage return (Enter key)
    call inputLocation     ; Call input location function to reset cursor
    jne input             ; If not Enter, repeat input
    je is0                ; If Enter, jump to is0

is0:
    cmp bl,30h            ; Compare input with ASCII code for '0'
    jne is1               ; If not '0', jump to is1

    ; Set background color and call functions for digit display
    mov ah,06h            ; Function to scroll up
    mov al,00             ; Scroll up 0 lines
    mov bh,40h            ; Set background color (40h)
    mov ch,01d            ; Set row (1)
    mov cl,01d            ; Set column (1)
    mov dh,11d            ; Set row for display (11)
    mov dl,14d            ; Set column for display (14)
    int 10h               ; BIOS interrupt to scroll up

    ; Call number and background color functions for digit display
    call number_0 
    call bg1
    call number_1
    call bg2
    call number_2
    call bg3
    call number_3
    call bg4
    call number_4
    call bg5
    call number_5
    call bg6
    call number_6
    call bg7
    call number_7
    call bg8
    call number_8
    call bg9
    call number_9
    call inputLocation     ; Reset cursor for next input
    call input             ; Call input again

is1:
    cmp bl,31h            ; Compare input with ASCII code for '1'
    jne is2               ; If not '1', jump to is2

    ; Set background color and call functions for digit display
    call bg0              ; Set background for '0'
    call number_0         ; Display '0'
    call bg2              ; Set background for '2'
    call number_2         ; Display '2'
    call bg3              ; Set background for '3'
    call number_3         ; Display '3'
    call bg4              ; Set background for '4'
    call number_4         ; Display '4'
    call bg5              ; Set background for '5'
    call number_5         ; Display '5'
    call bg6              ; Set background for '6'
    call number_6         ; Display '6'
    call bg7              ; Set background for '7'
    call number_7         ; Display '7'
    call bg8              ; Set background for '8'
    call number_8         ; Display '8'
    call bg9              ; Set background for '9'
    call number_9         ; Display '9'

    ; Set cursor position for the display
    mov bh,20h            ; Set color attribute (20h)
    mov ch,01d            ; Set row (1)
    mov cl,16d            ; Set column (16)
    mov dh,11d            ; Set row for display (11)
    mov dl,30d            ; Set column for display (30)
    int 10h               ; BIOS interrupt to set cursor position

    call number_1         ; Display '1'
    call inputLocation     ; Reset cursor for next input
    call input             ; Call input again

is2:
    cmp bl,32h            ; Compare input with ASCII code for '2'
    jne is3               ; If not '2', jump to is3

    ; Set background color and call functions for digit display
    call bg0              ; Set background for '0'
    call number_0         ; Display '0'
    call bg1              ; Set background for '1'
    call number_1         ; Display '1'
    call bg3              ; Set background for '3'
    call number_3         ; Display '3'
    call bg4              ; Set background for '4'
    call number_4         ; Display '4'
    call bg5              ; Set background for '5'
    call number_5         ; Display '5'
    call bg6              ; Set background for '6'
    call number_6         ; Display '6'
    call bg7              ; Set background for '7'
    call number_7         ; Display '7'
    call bg8              ; Set background for '8'
    call number_8         ; Display '8'
    call bg9              ; Set background for '9'
    call number_9         ; Display '9'

    ; Set cursor position for the display
    mov bh,10h            ; Set color attribute (10h)
    mov ch,01d            ; Set row (1)
    mov cl,32d            ; Set column (32)
    mov dh,11d            ; Set row for display (11)
    mov dl,46d            ; Set column for display (46)
    int 10h               ; BIOS interrupt to set cursor position

    call number_2         ; Display '2'
    call inputLocation     ; Reset cursor for next input
    call input             ; Call input again

is3:
    cmp bl,33h            ; Compare input with ASCII code for '3'
    jne is4               ; If not '3', jump to is4

    
    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 3
    mov bh,50h            ; Set color attribute (50h)
    mov ch,01d            ; Set row (1)
    mov cl,48d            ; Set column (48)
    mov dh,11d            ; Set unused row (11)
    mov dl,62d            ; Set unused column (62)
    int 10h               ; BIOS interrupt to set cursor position

    call number_3         ; Display digit 3
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is4:
    cmp bl,34h            ; Compare input with ASCII code for '4'
    jne is5               ; If not '4', jump to is5

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 4
    mov bh,60h            ; Set color attribute (60h)
    mov ch,01d            ; Set row (1)
    mov cl,64d            ; Set column (64)
    mov dh,11d            ; Set unused row (11)
    mov dl,78d            ; Set unused column (78)
    int 10h               ; BIOS interrupt to set cursor position

    call number_4         ; Display digit 4
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is5:
    cmp bl,35h            ; Compare input with ASCII code for '5'
    jne is6               ; If not '5', jump to is6

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 5
    mov bh,40h            ; Set color attribute (40h)
    mov ch,13d            ; Set row (13)
    mov cl,01d            ; Set column (1)
    mov dh,23d            ; Set unused row (23)
    mov dl,14d            ; Set unused column (14)
    int 10h               ; BIOS interrupt to set cursor position

    call number_5         ; Display digit 5
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is6:
    cmp bl,36h            ; Compare input with ASCII code for '6'
    jne is7               ; If not '6', jump to is7

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 6
    mov bh,40h            ; Set color attribute (40h)
    mov ch,13d            ; Set row (13)
    mov cl,16d            ; Set column (16)
    mov dh,23d            ; Set unused row (23)
    mov dl,30d            ; Set unused column (30)
    int 10h               ; BIOS interrupt to set cursor position

    call number_6         ; Display digit 6
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is7:
    cmp bl,37h            ; Compare input with ASCII code for '7'
    jne is8               ; If not '7', jump to is8

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 7
    mov bh,10h            ; Set color attribute (10h)
    mov ch,13d            ; Set row (13)
    mov cl,32d            ; Set column (32)
    mov dh,23d            ; Set unused row (23)
    mov dl,46d            ; Set unused column (46)
    int 10h               ; BIOS interrupt to set cursor position

    call number_7         ; Display digit 7
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is8:
    cmp bl,38h            ; Compare input with ASCII code for '8'
    jne is9               ; If not '8', jump to is9

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg9              ; Set background color for digit 9
    call number_9         ; Display digit 9

    ; Set cursor position for displaying digit 8
    mov bh,50h            ; Set color attribute (50h)
    mov ch,13d            ; Set row (13)
    mov cl,48d            ; Set column (48)
    mov dh,23d            ; Set unused row (23)
    mov dl,62d            ; Set unused column (62)
    int 10h               ; BIOS interrupt to set cursor position

    call number_8         ; Display digit 8
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is9:
    cmp bl,39h            ; Compare input with ASCII code for '9'
    jne is_enter          ; If not '9', jump to is_enter

    call bg0              ; Set background color for digit 0
    call number_0         ; Display digit 0
    call bg1              ; Set background color for digit 1
    call number_1         ; Display digit 1
    call bg2              ; Set background color for digit 2
    call number_2         ; Display digit 2
    call bg3              ; Set background color for digit 3
    call number_3         ; Display digit 3
    call bg4              ; Set background color for digit 4
    call number_4         ; Display digit 4
    call bg5              ; Set background color for digit 5
    call number_5         ; Display digit 5
    call bg6              ; Set background color for digit 6
    call number_6         ; Display digit 6
    call bg7              ; Set background color for digit 7
    call number_7         ; Display digit 7
    call bg8              ; Set background color for digit 8
    call number_8         ; Display digit 8

    ; Set cursor position for displaying digit 9
    mov bh,60h            ; Set color attribute (60h)
    mov ch,13d            ; Set row (13)
    mov cl,64d            ; Set column (64)
    mov dh,23d            ; Set unused row (23)
    mov dl,78d            ; Set unused column (78)
    int 10h               ; BIOS interrupt to set cursor position

    call number_9         ; Display digit 9
    call inputLocation     ; Reset cursor position for input
    call input             ; Call input function to read next character

is_enter:
    cmp bl,0Dh            ; Compare input with ASCII code for Enter (0Dh)
    je quit               ; If Enter is pressed, jump to quit
    call input            ; If not Enter, read the next input

quit:
    mov ah,4ch            ; Prepare to terminate the program
    int 21h               ; Call DOS interrupt to exit

bg0: 
    ; Print background color of 0
    mov ah,06h            ; Function to scroll the screen up
    mov al,00             ; Number of lines to scroll
    mov bh,10h            ; Background color (10h)
    mov ch,01d            ; Row to start
    mov cl,01d            ; Column to start
    mov dh,11d            ; Row to end
    mov dl,14d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg1:
    ; Print background color of 1
    mov bh,70h            ; Background color (70h)
    mov ch,01d            ; Row to start
    mov cl,16d            ; Column to start
    mov dh,11d            ; Row to end
    mov dl,30d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg2:
    ; Print background color of 2
    mov bh,60h            ; Background color (60h)
    mov ch,01d            ; Row to start
    mov cl,32d            ; Column to start
    mov dh,11d            ; Row to end
    mov dl,46d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg3:
    ; Print background color of 3
    mov bh,30h            ; Background color (30h)
    mov ch,01d            ; Row to start
    mov cl,48d            ; Column to start
    mov dh,11d            ; Row to end
    mov dl,62d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg4:
    ; Print background color of 4
    mov bh,40h            ; Background color (40h)
    mov ch,01d            ; Row to start
    mov cl,64d            ; Column to start
    mov dh,11d            ; Row to end
    mov dl,78d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg5:
    ; Print background color of 5
    mov bh,30h            ; Background color (30h)
    mov ch,13d            ; Row to start
    mov cl,01d            ; Column to start
    mov dh,23d            ; Row to end
    mov dl,14d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg6:
    ; Print background color of 6
    mov bh,50h            ; Background color (50h)
    mov ch,13d            ; Row to start
    mov cl,16d            ; Column to start
    mov dh,23d            ; Row to end
    mov dl,30d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg7:
    ; Print background color of 7
    mov bh,20h            ; Background color (20h)
    mov ch,13d            ; Row to start
    mov cl,32d            ; Column to start
    mov dh,23d            ; Row to end
    mov dl,46d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg8:
    ; Print background color of 8
    mov bh,70h            ; Background color (70h)
    mov ch,13d            ; Row to start
    mov cl,48d            ; Column to start
    mov dh,23d            ; Row to end
    mov dl,62d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

bg9:
    ; Print background color of 9
    mov bh,90h            ; Background color (90h)
    mov ch,13d            ; Row to start
    mov cl,64d            ; Column to start
    mov dh,23d            ; Row to end
    mov dl,78d            ; Column to end
    int 10h               ; BIOS interrupt to scroll the screen
    ret

number_0:   
    ; Display digit 0
    mov bh,00h            ; Set page number to 0
    mov ch,02d            ; Set row (Y position) to 2
    mov cl,04d            ; Set column (X position) to 4
    mov dh,02d            ; Unused row parameter, not utilized
    mov dl,11d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt 10h to display character at (ch, cl)

    ; Display another part of digit 0
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,02d            ; Set column (X position) to 2
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,03d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display yet another part of digit 0
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,02d            ; Set column (X position) to 2
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,03d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display more of digit 0
    mov bh,00h            ; Set page number to 0
    mov ch,10d            ; Set row (Y position) to 10
    mov cl,04d            ; Set column (X position) to 4
    mov dh,10d            ; Unused row parameter, not utilized
    mov dl,11d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display a part of digit 0 in a new location
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,12d            ; Set column (X position) to 12
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,13d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 0
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,12d            ; Set column (X position) to 12
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,13d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_0 subroutine
    
number_1:
    ; Display digit 1
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,28d            ; Set column (X position) to 28
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,29d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 1
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,28d            ; Set column (X position) to 28
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,29d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_1 subroutine

number_2:
    ; Display digit 2
    mov bh,00h            ; Set page number to 0
    mov ch,02d            ; Set row (Y position) to 2
    mov cl,36d            ; Set column (X position) to 36
    mov dh,02d            ; Unused row parameter, not utilized
    mov dl,43d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display more parts of digit 2
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,44d            ; Set column (X position) to 44
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,45d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 2
    mov bh,00h            ; Set page number to 0
    mov ch,06d            ; Set row (Y position) to 6
    mov cl,36d            ; Set column (X position) to 36
    mov dh,06d            ; Unused row parameter, not utilized
    mov dl,43d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 2
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,34d            ; Set column (X position) to 34
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,35d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display the last part of digit 2
    mov bh,00h            ; Set page number to 0
    mov ch,10d            ; Set row (Y position) to 10
    mov cl,36d            ; Set column (X position) to 36
    mov dh,10d            ; Unused row parameter, not utilized
    mov dl,43d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_2 subroutine

number_3:    
    ; Display digit 3
    mov bh,00h            ; Set page number to 0
    mov ch,02d            ; Set row (Y position) to 2
    mov cl,52d            ; Set column (X position) to 52
    mov dh,02d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt 10h to display character

    ; Display additional part of digit 3
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,60d            ; Set column (X position) to 60
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,61d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 3
    mov bh,00h            ; Set page number to 0
    mov ch,06d            ; Set row (Y position) to 6
    mov cl,52d            ; Set column (X position) to 52
    mov dh,06d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 3
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,60d            ; Set column (X position) to 60
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,61d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display the last part of digit 3
    mov bh,00h            ; Set page number to 0
    mov ch,10d            ; Set row (Y position) to 10
    mov cl,52d            ; Set column (X position) to 52
    mov dh,10d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_3 subroutine

number_4:
    ; Display digit 4
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,66d            ; Set column (X position) to 66
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,67d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display additional part of digit 4
    mov bh,00h            ; Set page number to 0
    mov ch,03d            ; Set row (Y position) to 3
    mov cl,76d            ; Set column (X position) to 76
    mov dh,05d            ; Unused row parameter, not utilized
    mov dl,77d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 4
    mov bh,00h            ; Set page number to 0
    mov ch,06d            ; Set row (Y position) to 6
    mov cl,68d            ; Set column (X position) to 68
    mov dh,06d            ; Unused row parameter, not utilized
    mov dl,75d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 4
    mov bh,00h            ; Set page number to 0
    mov ch,07d            ; Set row (Y position) to 7
    mov cl,76d            ; Set column (X position) to 76
    mov dh,09d            ; Unused row parameter, not utilized
    mov dl,77d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_4 subroutine

number_5:
    ; Display digit 5
    mov bh,00h            ; Set page number to 0
    mov ch,14d            ; Set row (Y position) to 14
    mov cl,04d            ; Set column (X position) to 4
    mov dh,14d            ; Unused row parameter, not utilized
    mov dl,11d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display additional part of digit 5
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,02d            ; Set column (X position) to 2
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,03d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 5
    mov bh,00h            ; Set page number to 0
    mov ch,18d            ; Set row (Y position) to 18
    mov cl,04d            ; Set column (X position) to 4
    mov dh,18d            ; Unused row parameter, not utilized
    mov dl,11d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 5
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,12d            ; Set column (X position) to 12
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,13d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display the last part of digit 5
    mov bh,00h            ; Set page number to 0
    mov ch,22d            ; Set row (Y position) to 22
    mov cl,04d            ; Set column (X position) to 4
    mov dh,22d            ; Unused row parameter, not utilized
    mov dl,11d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_5 subroutine
number_6:    
    ; Display digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,14d            ; Set row (Y position) to 14
    mov cl,20d            ; Set column (X position) to 20
    mov dh,14d            ; Unused row parameter, not utilized
    mov dl,27d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt 10h to display character

    ; Display additional part of digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,18d            ; Set column (X position) to 18
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,19d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,18d            ; Set row (Y position) to 18
    mov cl,20d            ; Set column (X position) to 20
    mov dh,18d            ; Unused row parameter, not utilized
    mov dl,27d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,28d            ; Set column (X position) to 28
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,29d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display the last part of digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,22d            ; Set row (Y position) to 22
    mov cl,20d            ; Set column (X position) to 20
    mov dh,22d            ; Unused row parameter, not utilized
    mov dl,27d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Final part of digit 6
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,18d            ; Set column (X position) to 18
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,19d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_6 subroutine

number_7:
    ; Display digit 7
    mov bh,00h            ; Set page number to 0
    mov ch,14d            ; Set row (Y position) to 14
    mov cl,36d            ; Set column (X position) to 36
    mov dh,14d            ; Unused row parameter, not utilized
    mov dl,43d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display additional part of digit 7
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,44d            ; Set column (X position) to 44
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,45d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 7
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,44d            ; Set column (X position) to 44
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,45d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_7 subroutine

number_8:
    ; Display digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,14d            ; Set row (Y position) to 14
    mov cl,52d            ; Set column (X position) to 52
    mov dh,14d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display additional part of digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,50d            ; Set column (X position) to 50
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,51d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,50d            ; Set column (X position) to 50
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,51d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,60d            ; Set column (X position) to 60
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,61d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display the last part of digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,60d            ; Set column (X position) to 60
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,61d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Finalize the display for digit 8
    mov bh,00h            ; Set page number to 0
    mov ch,18d            ; Set row (Y position) to 18
    mov cl,52d            ; Set column (X position) to 52
    mov dh,18d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    mov bh,00h            ; Set page number to 0
    mov ch,22d            ; Set row (Y position) to 22
    mov cl,52d            ; Set column (X position) to 52
    mov dh,22d            ; Unused row parameter, not utilized
    mov dl,59d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_8 subroutine

number_9:
    ; Display digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,14d            ; Set row (Y position) to 14
    mov cl,68d            ; Set column (X position) to 68
    mov dh,14d            ; Unused row parameter, not utilized
    mov dl,75d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt 10h to display character

    ; Display additional part of digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,66d            ; Set column (X position) to 66
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,67d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Continue displaying digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,15d            ; Set row (Y position) to 15
    mov cl,76d            ; Set column (X position) to 76
    mov dh,17d            ; Unused row parameter, not utilized
    mov dl,77d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display another part of digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,18d            ; Set row (Y position) to 18
    mov cl,68d            ; Set column (X position) to 68
    mov dh,18d            ; Unused row parameter, not utilized
    mov dl,75d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Display last part of digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,19d            ; Set row (Y position) to 19
    mov cl,76d            ; Set column (X position) to 76
    mov dh,21d            ; Unused row parameter, not utilized
    mov dl,77d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character

    ; Finalize the display for digit 9
    mov bh,00h            ; Set page number to 0
    mov ch,22d            ; Set row (Y position) to 22
    mov cl,68d            ; Set column (X position) to 68
    mov dh,22d            ; Unused row parameter, not utilized
    mov dl,75d            ; Unused column parameter, not utilized
    int 10h               ; Call BIOS interrupt to display character
    ret                    ; Return from number_9 subroutine

end main
