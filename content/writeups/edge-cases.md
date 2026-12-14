+++
title = "Edge cases"
date = 2026-01-02
description = "Test fixture for rendering edge cases; never published because it is a draft."
draft = true
[taxonomies]
tags = ["misc"]
[extra]
event = "Fixture"
toc = true
+++

## Template syntax in inline code

A server-side template injection probe looks like `{{7*7}}`, and a Jinja raw
block opens with `{% raw %}`. Both must reach the page as literal text.

## A long line

```text
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```

## A wide table

| Offset | Bytes      | Instruction    | Note                               |
| ------ | ---------- | -------------- | ---------------------------------- |
| 0x00   | `48 31 c0` | `xor rax, rax` | clear the return register          |
| 0x03   | `48 89 e7` | `mov rdi, rsp` | first argument points at the stack |
| 0x06   | `0f 05`    | `syscall`      | enter the kernel                   |
