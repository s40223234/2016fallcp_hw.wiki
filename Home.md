Leo 用法 :

ctrl+u=up line

ctrl+d=down

ctrl+r=right

ctrl+l=left

ctrl+b=python 程式

ctrl+i(intert)=create 節點

---------------
cmd :
pip install markdown
pip install palican
---------------
語言用法 : 
for i in range(1,50,2) :
              (起始值，尾數，增量)
---------------
10/24上課內容 : 
data3 = open("w6_group.txt").read()

group = data3.splitlines()

result_g = []

registered = []

for line in group:

    sline = line.split(",")[:-1]
#[:-1]這是刪除最後一位
    for m in sline:

        result_g.append(m)

print(result_g)

#registered = data.splitlines()[:-1]



