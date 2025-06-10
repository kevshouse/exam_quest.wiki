# rotone.c

### Think of this as a Lego brick.

```c
#include <unistd.h>

void rotone(char *s)
{
    int        i;
    if (!s)
        return ;
    i = 0;
    while (s[i] != '\0')
    {
        (s[i] >= 'a' && s[i] <= 'z' || (s[i]  >= 'A' && s[i] <= 'Z'))
        {
             if (s[i] == 'z')
                 s[i] = 'a';
             else if (s[i] == 'Z')
                 s[i] = 'A';
             else
                 s[i]++;
        }
        i++;
    }
}

```