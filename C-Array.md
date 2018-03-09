**strlen:**
int strlen(char *s)
{ 
char *p = s;
 while (*p != `${\backslash}0$);
 p++;
 return p-s;
}