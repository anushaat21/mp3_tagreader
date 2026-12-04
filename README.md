# MP3 Tag Reader and Editor in C

 Project Overview

The **MP3 Tag Reader and Editor** is a C programming project that allows users to read and modify metadata (ID3 tags) stored in MP3 audio files.

MP3 metadata contains information about a music file, such as the song title, artist, album, release year, composer and genre.

This project uses file handling, command-line arguments, structures, pointers and dynamic memory allocation in C.

 Features

- View MP3 file metadata.
- Edit song title.
- Modify artist name.
- Update album name.
- Change release year.
- Edit music genre.
- Modify composer information.
- Validate command-line arguments.
- Perform file operations using C.

 Technologies Used

- Programming Language: C
- Compiler: GCC
- Platform: Linux / Ubuntu
- Concepts:
  - File Handling
  - Pointers
  - Structures
  - Dynamic Memory Allocation
  - Command-Line Arguments
  - String Handling

 📂 Project Structure

```text
mp3_tag_reader/
│
├── main.c
├── view.c
├── view.h
├── edit.c
├── edit.h
├── types.h
└── sample.mp3
```

 Compilation

Compile the project using GCC:

```bash
gcc main.c view.c edit.c -o mp3_reader
```
Execution

**1. Display Help Menu**

```bash
./mp3_reader -h
```

**2. View MP3 Tags**

```bash
./mp3_reader -v sample.mp3
```

**3. Edit MP3 Tags**

Change Song Title:

```bash
./mp3_reader -e -t "New Song Title" sample.mp3
```

Change Artist:

```bash
./mp3_reader -e -A "New Artist" sample.mp3
```

Change Album:

```bash
./mp3_reader -e -a "New Album" sample.mp3
```

Change Year:

```bash
./mp3_reader -e -y "2026" sample.mp3
```

Change Genre:

```bash
./mp3_reader -e -c "Rock" sample.mp3
```

Change Composer:

```bash
./mp3_reader -e -C "Composer Name" sample.mp3
```

 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding MP3 ID3 metadata.
- Working with binary files.
- Implementing file read and write operations.
- Using structures and pointers.
- Handling command-line arguments.
- Managing dynamic memory allocation.
- Developing modular C programs.
 Author

**Anusha A T**

Electronics and Communication Engineering

GitHub: https://github.com/anushaat21


