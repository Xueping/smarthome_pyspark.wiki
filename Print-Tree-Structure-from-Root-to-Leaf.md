#Read Data from Decision Tree Model
```python
# Convert Tree to JSON
def tree_json(tree,resultsFile):
    
    if os.path.exists(resultsFile):
        os.remove(resultsFile)
    
    data = []
    f1  = codecs.open(resultsFile,"a+","utf-8")
    for line in tree.splitlines() : 
        if line.strip():
            print >> f1,line.decode('utf8')
            line = line.strip()
            data.append(line)
        else : break
        if not line : break
    res = []
    res.append({'name':'Root', 'children':parse(data[1:])})
    
    with open('output/structure.json', 'w') as outfile:
        json.dump(res[0], outfile)
    print ('Conversion Success !')
    f1.close()
    outfile.close()
    if os.path.exists('output/structure.rule.txt'):
        os.remove('output/structure.rule.txt')
    
    walk(res,'')
```

#Parse each line
```python
def parse(lines):
    block = []
    while lines :
        
        if lines[0].startswith('If'):
            bl = ' '.join(lines.pop(0).split()[1:]).replace('(', '').replace(')', '')
            block.append({'name':bl, 'children':parse(lines)})
            
            
            if lines[0].startswith('Else'):
                be = ' '.join(lines.pop(0).split()[1:]).replace('(', '').replace(')', '')
                block.append({'name':be, 'children':parse(lines)})
        elif not lines[0].startswith(('If','Else')):
            block2 = lines.pop(0)
            block.append({'name':block2})
        else:
            break    
    return block
```

#Print Tree Structure from Root to Leaf
```python
def walk(list1, path = ""):
    
    f2  = codecs.open('output/structure.rule.txt',"a+","utf-8") 
    
    for dic in list1:
        #print('about to walk', dic['name'], 'passing path -->', path)
        if(len(dic['children']) == 1):
            print >> f2, path+dic['name']+'->'+dic['children'][0]['name'].decode('utf8') 
#             print(path+dic['name']+'->'+dic['children'][0]['name'])
        else:
            walk(dic['children'], path+dic['name']+'->')

    f2.close()
```



