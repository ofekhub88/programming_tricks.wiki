Welcome to the programming_tricks wiki!

'''python
a="momkljhhamomallaboba"

def detect(text):
    if len(text) > 2:
      if text == text[::-1]:
        print(text)
        return 
      else: 
        for i in range(len(text)-2):
          if text[:-i-1] == text[:-i-1][::-1]:
            print(text[:-i-1]) 
            detect(text[-i-1:])
            return
        detect(text[1:])
    else:
       return 
detect(a)
'''
