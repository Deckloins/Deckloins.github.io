+++
title = "Star Expression"
date = 2026-10-15
description = "A file of bit-vector expressions, one per line, where each line evaluates to one byte of the output: solved with a small hand-written evaluator."
draft = false
[taxonomies]
tags = ["re"]
[extra]
event = "UnitedCTF 2026"
toc = false
+++

## Challenge

The challenge came with a single file, `star-expression.txt`, and nothing else.

## Recon

The script treats each line of the file as one expression written as an S-expression: a parenthesised list whose first element is an operator. The operators work on bit-vectors, which are fixed-width integers: the width is the number of bits, and arithmetic wraps around at that width. Their names, such as `bvadd`, `bvxor`, `extract` and `rotate_left`, are those of the SMT-LIB bit-vector theory. The script has no notion of variables, so it treats each line as a closed expression that can be computed directly rather than solved.

The challenge's file is not reproduced here. To show the format, here is a **made-up example written for this post, not the challenge's input**, in the syntax the solver accepts:

```text
; illustrative example written for this post
(bvxor #x2f #x40)
((_ extract 7 0) (bvadd (_ bv100 16) (_ bv7 16)))
((_ rotate_left 4) #x08)
```

The first line starts with `;`, so the solver skips it. The other three evaluate to `0x6f` (`o`), `0x6b` (`k`) and `0x80`. Run on this example, the solver prints:

```text
ok

```

The `0x80` byte comes out as the blank line: the solver replaces every `0x80` with a newline before printing.

## Approach

I did not recognise the expressions as a standard format that an existing tool could evaluate, so I wrote my own evaluator. I picked the set of operators to implement from what appeared in the file. This was my first try.

## Solution

The script below does three things.

1. `parse_sexpr` turns one line into a nested Python list. It pads every parenthesis with spaces, splits on whitespace, and uses a stack: `(` opens a new list, `)` closes the current one and appends it to its parent, and any other token is appended as a string.
2. `eval_bv` walks that list and returns a pair `(value, width in bits)`. A hex literal such as `#x4f` is 4 bits per digit. A constant `(_ bvN W)` is the number `N` masked to `W` bits. The indexed operators `extract`, `zero_extend`, `sign_extend`, `rotate_left` and `rotate_right` take their parameters from the `(_ ...)` head. `bvneg`, `bvnot` and `concat` are handled on their own, and the remaining two-operand operators (`bvadd`, `bvsub`, `bvmul`, `bvor`, `bvand`, `bvxor`, `bvshl`, `bvlshr`) compute the result and mask it to the width of the first operand.
3. The main block reads the file, skips blank lines and lines starting with `;`, and evaluates every other line. Only the value is kept; the width is dropped. The values go into a `bytearray`, so each line becomes exactly one byte of output, and a value outside 0 to 255 would raise an error. Finally every `0x80` byte is replaced with a newline and the buffer is decoded and printed.

```python
from pathlib import Path


def parse_sexpr(s: str):
  tokens = s.replace("(", " ( ").replace(")", " ) ").split()
  stack = [[]]
  for token in tokens:
    if token == "(":
      stack.append([])
    elif token == ")":
      completed = stack.pop()
      stack[-1].append(completed)
    else:
      stack[-1].append(token)
  return stack[0][0]


def eval_bv(ast) -> tuple[int, int]:
  """Evaluate the AST and return a tuple (value, width_in_bits)."""
  if isinstance(ast, str):
    if ast.startswith("#x"):
      val = int(ast[2:], 16)
      width = (len(ast) - 2) * 4
      return val, width
    raise ValueError(f"Unknown token: {ast}")

  match ast:
    case ["_", bv_val, width_str] if bv_val.startswith("bv"):
      w = int(width_str)
      return int(bv_val[2:]) & ((1 << w) - 1), w

    case [["_", "extract", hi_s, lo_s], arg]:
      val, _ = eval_bv(arg)
      hi, lo = int(hi_s), int(lo_s)
      w = hi - lo + 1
      return (val >> lo) & ((1 << w) - 1), w

    case [["_", "zero_extend", ext_s], arg]:
      val, w = eval_bv(arg)
      return val, w + int(ext_s)

    case [["_", "sign_extend", ext_s], arg]:
      val, w = eval_bv(arg)
      ext = int(ext_s)
      new_w = w + ext
      if val & (1 << (w - 1)):
        val |= ((1 << ext) - 1) << w
      return val & ((1 << new_w) - 1), new_w

    case [["_", "rotate_left", rot_s], arg]:
      val, w = eval_bv(arg)
      r = int(rot_s) % w
      mask = (1 << w) - 1
      return ((val << r) | (val >> (w - r))) & mask, w

    case [["_", "rotate_right", rot_s], arg]:
      val, w = eval_bv(arg)
      r = int(rot_s) % w
      mask = (1 << w) - 1
      return ((val >> r) | (val << (w - r))) & mask, w

    case ["bvneg", arg]:
      val, w = eval_bv(arg)
      return (-val) & ((1 << w) - 1), w

    case ["bvnot", arg]:
      val, w = eval_bv(arg)
      return (~val) & ((1 << w) - 1), w

    case ["concat", a1, a2]:
      v1, w1 = eval_bv(a1)
      v2, w2 = eval_bv(a2)
      return (v1 << w2) | v2, w1 + w2

    case [op, a1, a2]:
      v1, w = eval_bv(a1)
      v2, _ = eval_bv(a2)
      mask = (1 << w) - 1
      match op:
        case "bvadd":
          return (v1 + v2) & mask, w
        case "bvsub":
          return (v1 - v2) & mask, w
        case "bvmul":
          return (v1 * v2) & mask, w
        case "bvor":
          return (v1 | v2) & mask, w
        case "bvand":
          return (v1 & v2) & mask, w
        case "bvxor":
          return (v1 ^ v2) & mask, w
        case "bvshl":
          return (v1 << v2) & mask, w
        case "bvlshr":
          return (v1 >> v2) & mask, w


if __name__ == "__main__":
  lines = Path("star-expression.txt").read_text().splitlines()
  out = bytearray(
      eval_bv(parse_sexpr(l))[0]
      for l in lines
      if l.strip() and not l.startswith(";")
  )
  print(out.replace(b"\x80", b"\n").decode())
```

The evaluator is only as complete as the file needed. An operator it does not know falls through the inner `match` and returns `None`, which makes the script fail instead of printing a wrong byte.

## Takeaways

Do more research before settling on a suboptimal solution. Here, that meant recognising the expressions as a standard format that an existing tool could evaluate, instead of writing an evaluator from scratch.
