---
marp: true
theme: 2022cpl
class:
  - lead

paginate: true
---
<!-- _class: lead cover -->

# <span id = "small-caps">8. &nbsp; Pointers</span>

<br>

[Hengfeng Wei (魏恒峰)](https://hengxin.github.io/)
hfwei@hnu.edu.cn

![w:200](figs/cpp-logo.png)
Nov. 19, 2026

---

## <mark>Pointers and Arrays (<font color = red>7 sentences = 4 + 3</font>)</mark>

![w:700](figs/C++-Pointers.png)

## <mark>Dynamic Memory Management</mark>

<!-- ---
# Overview

![w:750](figs/C-Pointers.png)
![w:450](figs/Java-Pointers.jpg) -->

---
![w:700](figs/lets-code.jpeg)

### <mark>pointer.cpp &emsp; selection-sort.cpp</mark>
### <mark>pointer-array.cpp &emsp; pointer-const.cpp </mark>

---
## **<font color = red>Pointers**</font> provide an **abstraction** to **<font color = green>memory</font>**.

![w:550](figs/hnu-pointer.png)

---
# Variables (<mark>pointer.cpp</mark>)
<br>
<br>

### A <font color = red>variable</font> has its <mark>*type*</mark>, <mark>*value*</mark>, and <mark>*address*</mark>.
<br>

### A <font color = red>variable</font> can be used as a <mark>*lvalue*</mark> or a <mark>*rvalue*</mark>.

---
<font size = 12>

"A <mark>***pointer***</mark> is a <font color = red>***variable***</font> that
contains the <font color = green>***address***</font> of a variable."
</font>

![w:300](figs/KR.jpg)

---
<font size = 30>

<code>int *ptr = &var;</code>

"<font color = red>****ptr***</font> can occur in any context where <mark>***var***</mark> could"

</font>

![w:280](figs/KR.jpg)

---
# `swap` again (<mark>selection-sort.cpp</mark>)
<br>

![w:600](figs/swap.jpeg)

---
# Pointers and Arrays
<br>

<font size = 50>

In <font color = green>***expressions***</font>, the <font color = red>***name***</font> of an array is a synonym for the <mark>***address of its first element***</mark>.

</font>

---

<font size = 80>

<font color = red>**arr[i]**</font> is an <font color = blue>***lvalue***</font>

</font>

---

<font size = 80>

But an <font color = green>***array name*** </font> is <font color = red>**NOT**</font> a <font color = blue>***variable***</font>.

</font>

### (<mark>***unmodifiable lvalue***</mark>)

---

# Dynamic Memory Management (<mark>selection-sort.cpp</mark>)
<br>

## [new/new[]](https://en.cppreference.com/cpp/language/new)

## [delete/delete[]](https://en.cppreference.com/cpp/language/delete)

<!--
---

### [void *malloc(size_t size);](https://en.cppreference.com/w/c/memory/malloc)
<br>

### [void free(void *ptr);](https://en.cppreference.com/w/c/memory/free) -->

---
![bg w:1100](figs/thank-you.png)