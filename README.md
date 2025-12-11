# pyth3
  
#cancatenation
first_name="prabuddha"
last_name="murthy"
full_name=first_name+" "+last_name  # " " is used for space
print(full_name) #output= prabuddha murthy

#repitition

string="hi"
print(string*5) #output=hi hi hi hi hi

#string methods
print(string.strip()*2) #strip() is used skip space between strings
print(string.upper()) #upper() is used for capital letters 
print(string.lower()) #lower() is used for small letters
print(string.replace("hi","bye")) #replace() is used to replace string

convo= '''prabuddha said "hi"
akash said "hello" '''
print(convo)        
        
print(len(string)) #len() is used for finding  length of string

#accessing string characters
word="india"
#logic: positin-1
print(word[0]) # output=i
print(word[1]) # output=n
print(word[2]) # output=d
print(word[3]) # output=i
print(word[4]) # output=a

#string slicing
name="prabuddha"
print(name[0:9]) # op:prabuddha
print(name[1:8]) # op:rabuddh
print(name[2:7]) # op:abudd
print(name[:8]) # op:prabuddh
print(name[1:]) # op:rabuddha
#for reverse count examples
print(name[-1]) #op:a
print(name[-2]) # op:h

#to skip letters of strings
print(name[::2]) #op:pauda
print(name[::3]) #op:pbd
