<%*  
const name = '橘子哥'  
const createTime = tp.file.creation_date()  
let modificationDate = tp.file.last_modified_date("dddd Do MMMM YYYY HH:mm:ss")
%>

---
createTime: <% createTime %>  
modificationDate: <% modificationDate %>
description: 
category: 
smallClass: 

---

# <% tp.file.title %>

