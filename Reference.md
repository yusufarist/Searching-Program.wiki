Some of the main lines of the program are references from 
[AI Search Algorithms by Chutholian](https://github.com/chitholian/AI-Search-Algorithms). 

For example is the following line:

```python
def breadth_first_search(self, asal, tujuan):
    found, fringe, visited, sumber = False, deque([asal]), set([asal]), {asal: None}

    while not found and len(fringe):
        kota_sekarang = fringe.pop()

        if kota_sekarang == tujuan:
            found = True
            break

        for kota in self.neighbors(kota_sekarang):
            if kota not in visited:
                visited.add(kota)
                fringe.appendleft(kota)
                sumber[kota] = kota_sekarang

    print("\nBreadth First Search", end = '')

    if found:
        print()
        return sumber
    else:
        print('\nTidak Ada Rute dari {} ke {}'.format(asal, tujuan))
```
Of course I changed some parts like variables and a little logic.