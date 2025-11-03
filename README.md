# Add-Binary
class Solution:  def addBinary(self,a,b):   i,j,c=len(a)-1,len(b)-1,0;r=[]   while i>=0 or j>=0 or c:    t=c    if i>=0:t+=int(a[i]);i-=1    if j>=0:t+=int(b[j]);j-=1    r.append(str(t%2));c=t//2   return''.join(r[::-1])
