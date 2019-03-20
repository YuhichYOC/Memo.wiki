#### FindIndex.h  
```c
#ifndef INCLUDE_STDIO_H
#define INCLUDE_STDIO_H
#include <stdio.h>
#endif /* INCLUDE_STDIO_H */

#ifndef INCLUDE_STDLIB_H
#define INCLUDE_STDLIB_H
#include <stdlib.h>
#endif /* INCLUDE_STDLIB_H */

#ifndef INCLUDE_STRING_H
#define INCLUDE_STRING_H
#include <string.h>
#endif /* INCLUDE_STRING_H */

typedef struct _fi {
    char * arg;
    int size;
    int start;
    int end;
    void (* set)(struct _fi *, char *);
    struct _fi * (* within)(struct _fi *, char, char *);
    struct _fi * (* next)(struct _fi *, char);
    struct _fi * (* tail)(struct _fi *, char);
    struct _fi * (* skip)(struct _fi *, int);
    int (* getStartIndex)(struct _fi *);
    int (* getEndIndex)(struct _fi *);
    void (* dispose)(struct _fi *);
} FindIndex;

FindIndex * FindIndex_init(FindIndex *);
```
#### FindIndex.c  
```c
#include "FindIndex.h"

bool find(char, char *);

void fi_set(FindIndex * fi, char * value) {
    fi->arg = value;
    fi->size = strlen(value);
    fi->start = 0;
    fi->end = 0;
}

FindIndex * fi_within(FindIndex * fi, char target, char * exclude) {
    for (int i = fi->end; fi->size > i; ++i) {
        if (target == fi->arg[i]) {
            if (0 == fi->start) {
                fi->start = i;
            }
            fi->end += i - fi->end;
            return fi;
        }
        else if (!find(target, exclude)) {
            break;
        }
    }
    fi->start = -1;
    fi->end = -1;
    return fi;
}

FindIndex * fi_next(FindIndex * fi, char target) {
    for (int i = fi->end; fi->size > i; ++i) {
        if (target == fi->arg[i]) {
            if (0 == fi->start) {
                fi->start = i;
            }
            fi->end += i - fi->end;
            return fi;
        }
    }
    fi->start = -1;
    fi->end = -1;
    return fi;
}

FindIndex * fi_tail(FindIndex * fi, char target) {
    for (int i = fi->size; fi->end < i; --i) {
        if (target == fi->arg[i]) {
            if (0 == fi->start) {
                fi->start = i;
            }
            fi->end = i;
            return fi;
        }
    }
    fi->end = fi->size - 1;
    return fi;
}

FindIndex * fi_skip(FindIndex * fi, int s) {
    fi->end += s;
    return fi;
}

int fi_getStartIndex(FindIndex * fi) {
    return fi->start;
}

int fi_getEndIndex(FindIndex * fi) {
    return fi->end;
}

void fi_dispose(FindIndex * fi) {
    free(fi);
}

FindIndex * FindIndex_init(FindIndex * fi) {
    fi->set = fi_set;
    fi->within = fi_within;
    fi->next = fi_next;
    fi->tail = fi_tail;
    fi->skip = fi_skip;
    fi->getStartIndex = fi_getStartIndex;
    fi->getEndIndex = fi_getEndIndex;
    fi->dispose = fi_dispose;
    return fi;
}


/*  ------- Private Methods -------  */

bool find(char target, char * exclude) {
    int l = strlen(exclude);
    for (int i = 0; l > i; ++i) {
        if (exclude[i] == target) {
            return true;
        }
    }
    return false;
}
```