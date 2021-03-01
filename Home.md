### Jenkins สามารถ Pull code จาก GitHub ได้อย่างไร


![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/j1.png?raw=true)


1.เลือกเมนู New Item แล้วมาตั้งชื่อ ชื่อในทีนี้ควรตั้งให้สื่อพฤติกรรมของ Jenkins ครับ โดยผมตั้งว่า ‘pull-code’ ตามสิ่งที่อยากให้ Jenkins ทำ เลือกเป็น Freestyle Project แล้วกด OK

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/j2.png?raw=true)


2.ต่อมาเราจะเจอกับหน้า Setting โดยตรงนี้ หัวข้อที่เป็น Source Code Management เลือกเป็น github โดย repository ที่นำมาใช้เป็น public จากนั้น กด apply


![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/j3.png?raw=true)


3.กด Build Now หากงานนี้ทำสำเร็จ เราจะเห็น Build History ขึ้น Job แรกของเราเป็น #1 ขึ้นมา พร้อมไฟสีฟ้า

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/j4.png?raw=true)


4.ตรวจสอบกันว่า Job นี้ทำการ Pull Code ของเราลงมาแล้วจริง ๆ โดยกดเมนู Workspace ลองทำการสร้างไฟล์ และ push ขึ้นไปบน repository ของเรา
จากนั้นรอประมาณ 1 นาทีเพื่อรอดูการเปลี่ยนแปลง

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/j5.png?raw=true)

5.มีงานเกิดขึ้นมาอีก1งาน แสดงว่า jenkins สามารถ pullcode ได้

### Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ

###  Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้

1.click new item ให้เราตั้งชื่อโปรเจคให้เรียบร้อย แล้วกดเลือกหัวข้อ Freestyle project แล้วกด OK

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/r1.png?raw=true)


2.กรอกรายละเอียด เขียนเลื่อนลงมาด้านล่างจะเจอหัวข้อ Source Code Management ให้เลือกช่อง Git แล้วให้นำ 
URL ของ Git ที่เรานำไฟล์ Robot Framework ไปอัพไว้มาใส่ในช่อง Repository URL

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/r2.png?raw=true)


3.เมื่อ save เสร็จเรียบร้อยละแสดงหน้านี้ขึ้นมา แล้วให้กด Build now ทางด้านซ้ายมือเพื่อให้ jenkins build เจ้าตัว Robot Framework 

![](https://github.com/teerapat5678/Assignment-1/blob/master/image-jenkins/r3.png?raw=true)



