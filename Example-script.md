This is the script used in the "Banana Simulator" demo project.

```cpp
int DLLHandle = 0;

///You've seen this function enough times already, I bet.
int SetTextParam(string text,int offset)
{
   for(int k = offset; k < 200;k++) iDLLArraySet(k,0);

   int lim = iStringLen(text); //gets string length
   int i;
   for(i = offset ; i < lim+offset ; i++)
   {
      iDLLArraySet(i,text[i-offset]);
   }
   iDLLArraySet(i+1,0);
   return lim;
}

void Main()
{
   if(iInitializing())
   {
      DLLHandle = iDLLLoad(".\\3DRad_res\\objects\\Script\\3DRad Discord Rich Presence.dll");
      if(DLLHandle != 0)
      {
            iDLLCall(DLLHandle,"Initialize",0);
          
            SetTextParam("829074379941347349",0);
            iDLLCall(DLLHandle,"SetAppID",0);

            SetTextParam("test_image",0);
            iDLLCall(DLLHandle,"SetLargeImageKey",0);

            SetTextParam("BANANAS ROTATE",0);
            iDLLCall(DLLHandle,"SetState",0);

            iObjectTextSet(OBJ_0,"Ok");
            iDLLCall(DLLHandle,"Start",0);
            iDLLCall(DLLHandle,"UpdatePresence",0);
       }
      else
      {
          iObjectTextSet(OBJ_0,"Not Ok");
      }
   }
   if(iDeinitializing())
   {
      if(DLLHandle != 0) 
      {
         iDLLCall(DLLHandle,"Shutdown",0);
         iDLLUnload(DLLHandle);
      }
   }
}
```