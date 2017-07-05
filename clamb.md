# -*- coding: utf-8 -*-
import requests  
import re  

def getHTMLText(url):  
    try:  
        r = requests.get(url, timeout = 30)  
        r.raise_for_status()  
        r.encoding= r.apparent_encoding  
        return r.text  
    except:  
        return ""  
  
  
def paserPage(list,html):  
    try:  
        plt = re.findall(r'\"view_price\"\:\"[\d.]*\"',html)  
        tlt = re.findall(r'\"raw_title\"\:\".*?\"',html)  
        sls = re.findall(r'\"view_sales\"\:\".*?\"',html)  
        for i in range(len(plt)):  
            price = eval(plt[i].split(':')[1])  
            title = eval(tlt[i].split(':')[1])  
            sales = eval(sls[i].split(':')[1])  
            list.append([price,title,sales])  
    except:  
        print("����")   
  
  
def printGoodsList(list):  
    tplt ="{:4}\t{:8}\t{:4}\t{:16}"  
    print(tplt.format("���", "�۸�",  "����", "��Ʒ"))  
    count = 0  
    for g in list:  
        count=count+1  
        print(tplt.format(count,g[0],g[2],g[1]))  
        
  
def main():  
    goods = 'ƻ��'  
    depth = 3 #��ȡҳ��  
    start_url = 'https://s.taobao.com/search?q=' + goods  
    infoList = []  
    for i in range(depth):  
        try:  
            url = start_url + '&s=' + str(44*i)  
            html = getHTMLText(url)  
            shtml=html
            #print type(shtml)
            #with open('e:/goods_{}.txt'.format(str(i)),'w') as f:f.write(shtml) 
            paserPage(infoList,html)             
        except:  
            continue  
    #print(infoList)  
    printGoodsList(infoList)  

if __name__ == "__main__":
    main()