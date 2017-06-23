- black jack 에서 사용하는 카드구현

`void pic(int num) {`
	`int cardNum;`

	`cardNum = num % 100;`
	`switch (cardNum) {`
	`case 1: {`
		`printf("******\n");`
		`printf("*    *\n");`
		`printf("*  A *\n");`
		`printf("*    *\n");`
		`printf("******\n");`
		`break;`
	`}`
	`case 2:`
	`case 3:`
	`case 4:`
	`case 5:`
	`case 6:`
	`case 7:`
	`case 8:`
	`case 9:`
	`case 10: {`
		`printf("******\n");`
		`printf("*    *\n");`
		`printf("* %2d *\n", cardNum);`
		`printf("*    *\n");`
		`printf("******\n");`
		`break;`
	`}`
	`case 11: {`
		`printf("******\n");`
		`printf("*    *\n");`
		`printf("*  J *\n");`
		`printf("*    *\n");`
		`printf("******\n");`
		`break;`
	`}`
	`case 12: {`
		`printf("******\n");`
		`printf("*    *\n");`
		`printf("*  Q *\n");`
		`printf("*    *\n");`
		`printf("******\n");`
		`break;`
	`}`
	`case 13: {`
		`printf("******\n");`
		`printf("*    *\n");`
		`printf("*  K *\n");`
		`printf("*    *\n");`
		`printf("******\n");`
		`break;`
	`}`
	`} //end switch`
`}`

---------------------------------------------------------------------------------
- a값 1과 11로 나누는 부분


`if (playerCards[i] % 100 == 1) {`
   

      `printf("%d번째 카드 A의 값을 1또는 11로 선택해주세요 : ", i + 1);`
			`do {`
				`scanf("%i", &aChoice); `
				`fflush(stdin);`
				`switch (aChoice) {`
				`case 1:`
					`break;`
				`case 11:`
					`break;`
				`default:`
					`printf("\t1 또는 11로 답해주세요!!\n");`
					`break;`
				`} `
			`} while (aChoice != 1 && aChoice != 11);`

			`if (aChoice == 11) {`
				`printf("당신은 A의 값을 11로 선택했습니다.\n");`
				`playerSum = playerSum + 11;`
			`}`
			`else if (aChoice == 1) {`
				`printf("당신은 A의 값을 1로 선택했습니다.\n");`
				`playerSum = playerSum + 1;`