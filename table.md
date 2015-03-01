
| [Home](Home) [[home.png]] | [Data](Data) [[data.png]] | Leaner Data Mining |
| --- | --- | --- |


## The Era Pattern

Run over the data using a window of size _era_.  For
each era, shuffle the data order. Return one row at
a time. Flag if this is the first row. Return 
at least _want_ number of rows.

````python
def eras(file,size=None):
  t = table0()
  size = size or the.TABLE.era
  def chunks():
    chunk = []
    for row in rows(file):
      if not t.all:
         header(row,t)
      else:
        chunk += [Row(row,t)]
        if len(chunk) >= size:
          yield chunk
          chunk=[]
    if chunk: yield chunk
  era=0
  for chunk in chunks():
    if the.TABLE.shuffle:
      chunk = shuffle(chunk)
    yield t,chunk,era
    era += 1
````

## The Table Pattern

The first row contains header info. All other rows are data.
Yield all rows, after updating header and row data information.

````python
def table0():
  return o(num=[],sym=[],ord=[],
           more=[],less=[],klass=[],inSym=[], inNum=[],
           n=0,rows=[],
           indep=[],dep=[],all=[])

def header(row,t=None):
  t = t or table0()
  opt = the.TABLE
  t["spec"]= row
  def dep(z) :
    return  opt.klass in z or \
            opt.less  in z or  \
            opt.more  in z
  for col,txt in enumerate(row):
    (klass,at)   = ((N,t.num) if   opt.num in txt
                              else (S,t.sym))
    header       = klass()
    header.name  = txt
    header.col   = col
    at          += [header]
    (t.dep if dep(txt) else t.indep).append(header)
    if opt.klass in txt : t.klass += [header]
    if opt.more  in txt : t.more  += [header]
    if opt.less  in txt : t.less  += [header]
    t.all += [header]
  for z in t.indep:
    (t.inNum if   isinstance(z,N)
             else t.inSym).append(z)
  return t

def theKlass(t,row): return row[t.klass[0].col]

def theKlasses(t,rows):
  return [theKlass(t,row) for row in rows]

def cells(row,headers):
  for header in headers:
    cell = row[header.col]
    if cell is not the.TABLE.skip:
      yield cell,header

def cells2(row1,row2,headers):
  skip = lambda z: z == the.TABLE.skip
  for header in headers:
    v1 = row1[header.col]
    v2 = row2[header.col]
    if not (skip(v1) and skip(v2)):
      yield v1, v2, header
````
