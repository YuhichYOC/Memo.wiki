#### Tokens.h  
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

#ifndef INCLUDE_FINDINDEX_H
#define INCLUDE_FINDINDEX_H
#include "FindIndex.h"
#endif /* INCLUDE_FINDINDEX_H */

typedef struct _t {
    int size;
    char * in;
    int c;
    char ** out;
    void (* setRowSize)(struct _t *, int);
    void (* scan)(struct _t *);
    struct _t * (* cut)(struct _t *);
    struct _t * (* skip)(struct _t *, int);
    char * (* get)(struct _t *, int);
    void (* dispose)(struct _t *);
} Tokens;

Tokens * t_init(Tokens *);
```
#### Tokens.c  
```c
#include "Tokens.h"

int extend(Tokens *);
int seek(Tokens *);

void t_setRowSize(Tokens * t, int s) {
    t->size = s;
}

void t_scan(Tokens * t) {
    t->in = (char *)malloc(t->size);
    for (int i = 0; t->size > i; ++i) {
        t->in[i] = 0;
    }
    scanf("%s\n", t->in);
}

Tokens * t_cut(Tokens * t) {
    int length = seek(t);
    extend(t);
    t->out[t->c] = (char *)malloc(length);
    for (int i = 0; length > i; ++i) {
        t->out[t->c][i] = 0;
    }
    for (int j = 0; length > j; ++j) {
        t->out[t->c][j] = t->in[j];
    }
    t->out[t->c][length] = 0;
    t->c = t->c + 1;
    return t;
}

Tokens * t_skip(Tokens * t, int offset) {
    int length = seek(t);
    int size = strlen(t->in);
    for (int i = (length + offset); size > i; ++i) {
        t->in[i - (length + offset)] = t->in[i];
    }
    for (int j = size - (length + offset); size > j; ++j) {
        t->in[j] = 0;
    }
    return t;
}

char * t_get(Tokens * t, int i) {
    return t->out[i];
}

void t_dispose(Tokens * t) {
    free(t->in);
    for (int i = 0; t->c - 1 > i; ++i) {
        free(t->out[i]);
    }
    free(t->out);
    free(t);
}

Tokens * t_init(Tokens * t) {
    t->c = 0;
    t->setRowSize = t_setRowSize;
    t->scan = t_scan;
    t->cut = t_cut;
    t->skip = t_skip;
    t->get = t_get;
    t->dispose = t_dispose;
    return t;
}

int extend(Tokens * t) {
    if (0 == t->c) {
        t->out = (char **)malloc(sizeof(char *));
    }
    else {
        t->out = (char **)realloc(t->out, sizeof(char *) * (t->c + 1));
    }
    if (NULL == t->out) {
        return -1;
    }
    return 0;
}

int seek(Tokens * t) {
    FindIndex * f_n = (FindIndex *)malloc(sizeof(FindIndex));
    f_n = fi_init(f_n);
    f_n->set(f_n, t->in);
    f_n = f_n->next(f_n, ',');
    if (0 <= f_n->end) {
        int p_n = f_n->end;
        f_n->dispose(f_n);
        return p_n;
    }
    f_n->set(f_n, t->in);
    f_n = f_n->tail(f_n, ',');
    int p_t = f_n->end;
    f_n->dispose(f_n);
    return p_t;
}
```