	#include <stdio.h>
	#include <string.h>
	
	char g_para001[20];
	char g_para002[20];
	char g_para003[20];
	char g_para004[20];
	char g_para005[20];
	char g_para006[20];
	char g_para007[20];
	char g_para008[20];
	char g_para009[20];
	char g_para011[20];
	char g_para013[20];
	
	typedef enum WORK_TYPE {
	    W001,
	    W002,
	    W003,
	    W004
	} WORK_TYPE;
	
	void setParameters() {
	    memset(g_para001, '\0', 20);
	    memset(g_para002, '\0', 20);
	    memset(g_para003, '\0', 20);
	    memset(g_para004, '\0', 20);
	    memset(g_para005, '\0', 20);
	    memset(g_para006, '\0', 20);
	    memset(g_para007, '\0', 20);
	    memset(g_para008, '\0', 20);
	    memset(g_para009, '\0', 20);
	    memset(g_para011, '\0', 20);
	    memset(g_para013, '\0', 20);
	    strcpy(g_para001, "parameter 001");
	    strcpy(g_para002, "parameter 002");
	    strcpy(g_para003, "parameter 003");
	    strcpy(g_para004, "parameter 004");
	    strcpy(g_para005, "parameter 005");
	    strcpy(g_para006, "parameter 006");
	    strcpy(g_para007, "parameter 007");
	    strcpy(g_para008, "parameter 008");
	    strcpy(g_para009, "parameter 009");
	    strcpy(g_para011, "parameter 011");
	    strcpy(g_para013, "parameter 013");
	}
	
	WORK_TYPE argToWorkType(char * arg) {
	    if (0 == strcmp(arg, "W001")) {
	        return W001;
	    } else if (0 == strcmp(arg, "W002")) {
	        return W002;
	    } else if (0 == strcmp(arg, "W003")) {
	        return W003;
	    } else {
	        return W004;
	    }
	}
	
	void main(int argc, char * argv) {
	    char query[2000];
	    char buf[200];
	    if (2 > argc) {
	        return;
	    }
	    setParameters();
	    memset(query, '\0', 2000);
	    memset(buf, '\0', 200);
	    strcpy(query, "INSERT INTO ORDERS ");
	    strcat(query, "( COL1, COL2, ");
	    strcat(query, "COL3, COL4, COL5, ");
	    if (W001 == argToWorkType(argv[1])) {
	        strcat(query, "COL7, COL9, ");
	    } else if (W003 == argToWorkType(argv[1])) {
	        strcat(query, "COL11, COL6, ");
	    }
	    if (W004 == argToWorkType(argv[1])) {
	        strcat(query, "COL13, COL8, ");
	    }
	    strcat(query, ") values ( ");
	    sprintf(buf
	          , "'%s', '%s', '%s', '%s', '%s' "
	          , g_para001
	          , g_para002
	          , g_para003
	          , g_para004
	          , g_para005
	          );
	    strcat(query, buf);
	    if (W001 == argToWorkType(argv[1])) {
	        memset(buf, '\0', 200);
	        sprintf(buf, "'%s', '%s', ", g_para007, g_para009);
	        strcat(query, buf);
	    } else if (W003 == argToWorkType(argv[1])) {
	        memset(buf, '\0', 200);
	        sprintf(buf, "'%s', '%s', ", g_para011, g_para006);
	        strcat(query, buf);
	    }
	    if (W004 == argToWorkType(argv[1])) {
	        memset(buf, '\0', 200);
	        sprintf(buf, "'%s', '%s', ", g_para013, g_para008);
	        strcat(query, buf);
	    }
	    strcat(query, ");");
	    printf(query);
	}