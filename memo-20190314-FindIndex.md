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



typedef struct _char_at {
	char * arg;
	int size;
	int start;
	int end;
	void (* set)(struct _char_at *, char *);
	struct _char_at * (* with)(struct _char_at *, char, char *);
	struct _char_at * (* next)(struct _char_at *, char);
	struct _char_at * (* tail)(struct _char_at *, char);
	struct _char_at * (* skip)(struct _char_at *, int);
	int (* getStart)(struct _char_at *);
	int (* getEnd)(struct _char_at *);
	void (* dispose)(struct _char_at *);
} Char_At;

Char_At * Char_At_init(Char_At *);




int char_at_find(char, char *);

void char_at_set(Char_At * c, char * value) {
	c->arg = value;
	c->size = strlen(value);
	c->start = 0;
	c->end = 0;
}

Char_At * char_at_with(Char_At * c, char target, char * exclude) {
	for (int i = c->end; c->size > i; ++i) {
		if (target == c->arg[i]) {
			if (0 == c->start) {
				c->start = i;
			}
			c->end += i - c->end;
			return c;
		}
		else if (0 <= char_at_find(target, exclude)) {
			break;
		}
	}
	c->start = -1;
	c->end = -1;
	return c;
}

Char_At * char_at_next(Char_At * c, char target) {
	for (int i = c->end; c->size > i; ++i) {
		if (target == c->arg[i]) {
			if (0 == c->start) {
				c->start = i;
			}
			c->end += i - c->end;
			return c;
		}
	}
	c->start = -1;
	c->end = -1;
	return c;
}

Char_At * char_at_tail(Char_At * c, char target) {
	for (int i = c->size; c->end < i; --i) {
		if (target == c->arg[i]) {
			if (0 == c->start) {
				c->start = i;
			}
			c->end = i;
			return c;
		}
	}
	c->end = c->size - 1;
	return c;
}

Char_At * char_at_skip(Char_At * c, int s) {
	c->end += s;
	return c;
}

int char_at_getStart(Char_At * c) {
	return c->start;
}

int char_at_getEnd(Char_At * c) {
	return c->end;
}

void char_at_dispose(Char_At * c) {
	free(c);
}

Char_At * Char_At_init(Char_At * c) {
	c->set = char_at_set;
	c->with = char_at_with;
	c->next = char_at_next;
	c->tail = char_at_tail;
	c->skip = char_at_skip;
	c->getStart = char_at_getStart;
	c->getEnd = char_at_getEnd;
	c->dispose = char_at_dispose;
	return c;
}

int char_at_find(char target, char * exclude) {
	int l = strlen(exclude);
	for (int i = 0; l > i; ++i) {
		if (exclude[i] == target) {
			return i;
		}
	}
	return -1;
}
```