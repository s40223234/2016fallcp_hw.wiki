Leo 用法 :

ctrl+u=up line

ctrl+d=down line

ctrl+r=right line

ctrl+l=left line

ctrl+b=python 程式

ctrl+i(intert)=create 節點

---------------
cmd : 

cd XXXXXX

git add.

git commit -m "    "

git push

git clone XXXXXXXXXXXX

git clone XXXXXXXXXXXX 後面加OOO 就是把這東西放到OOO的子目錄下

git branch 看現在是在哪個branch

git checkout XXXXXXX  把資料遷到XXXXXX

pip install markdown

pip install palican

---------------
語言用法 : 

for i in range(1,50,2) :

              (起始值，尾數，增量)

---------------

投影片快捷鍵

* 利用箭頭上下前後換頁

* 按 f 鍵進入全螢幕模式 (full screen)

* 按 s 鍵可以顯示投影片筆記 (show)

* 按 o 鍵可以切換單張或全域檢視 (overview)

* 按 b 或 . 鍵可以切換螢幕黑屏 (black)

* 按 Esc 可以退出全螢幕或全域檢視 (Escape)

---------------
leo editor是一個編輯器是用python所寫的，這個編輯器是可以用樹狀架構來編輯，樹狀架構可以安排重屬關係，也可以幫資料分門別類。
通識是機械設計工程師養分。
---------------

#9/19上課內容(Week 2) : 
這是在網頁上show出學號 : https://s40223234.github.io/

---------------

#9/26上課內容(Week 3) : 
這是ShareX : https://getsharex.com/#

這是虎尾科大機械設計工程的vimeo : https://vimeo.com/user24079973

---------------

#10/3上課內容(Week 4) :
上課內容Vimeo : https://vimeo.com/185280477

上課內容Vimeo : https://vimeo.com/185284719

上課內容Vimeo : https://vimeo.com/185288724

---------------
#10/17上課內容(Week 6) : 
課程投影片 : https://mdecourse.github.io/2016fallcpa/#/

CADLab : http://cadlab.mde.tw/post/index.html

---------------
#10/24上課內容(Week 7) : 

data3 = open("w6_group.txt").read()

group = data3.splitlines()

result_g = []

registered = []

for line in group:

    sline = line.split(",")[:-1]

#上一行的[:-1]是刪除最後一位

    for m in sline:

        result_g.append(m)

#print(result_g)

data = open("w6_list.txt").read()

reistered = data.splitlines()[:-1]

#print(registered)

for i in registered :

    if i not in result_g:

        print(i)

---------------

#10/31上課內容(Week 8) : 

data2 = open("w6_group.txt").read()

#print(data2)

group = data2.splitlines()

#print(group[0])

result_g = []

for i in group:

    #print(i)

    #print(i.split(",")[:-1])

    for j in i.split(",")[:-1]:

        result_g .append(j)

print(result_g)

data3 = open("w6_list.txt").read()

registered = data3.splitlines()

print(registered)

for m in registered :

    if m not in result_g:

        print(m)

