# Byte Pair Encoding (BPE) Tokenizer From Scratch

- [bpe-from-scratch-simple.ipynb](bpe-from-scratch-simple.ipynb) contains optional (bonus) code that explains and shows how the BPE tokenizer works under the hood; this is geared for simplicity and readability.
- <font color="#64B5F6"><b>
ประกอบด้วยโค้ดเสริม (โบนัส) ที่อธิบายและแสดงให้เห็นกลไกการทำงานเบื้องหลังของตัวแบ่งโทเค็นแบบ BPE `(Byte Pair Encoding tokenizer)` โดยเนื้อหาส่วนนี้ถูกออกแบบมาให้มีความเรียบง่ายและอ่านทำความเข้าใจได้ง่าย</b></font>

- [bpe-from-scratch.ipynb](bpe-from-scratch.ipynb) implements a more sophisticated (and much more complicated) BPE tokenizer that behaves similarly as tiktoken with respect to all the edge cases; it also has additional functionality for loading the official GPT-2 vocab.
- <font color="#64B5F6"><b>สร้างตัวแบ่งโทเค็นแบบ `BPE`, `Byte Pair Encoding` ที่มีความซับซ้อนมากขึ้น (และเข้าใจยากกว่าเดิมมาก) ซึ่งทำงานได้ใกล้เคียงกับ tiktoken ในการรับมือกับกรณีพิเศษหรือข้อยกเว้นต่างๆ (Edge cases) ทั้งหมด นอกจากนี้ยังมีฟังก์ชันเสริมสำหรับโหลดพจนานุกรมคำศัพท์ (Vocab) อย่างเป็นทางการของ GPT-2 อีกด้วย</b></font>