Project 1 - Creating an executive data summary

In the exercise Creating an Executive Data Summary, i was asked to put into practice a range of formatting and calculation techniques that you have learned over the past couple of weeks. 
My task in this exercise was to create an executive summary of a business’s month-by-month profit margin performance for Quarter 1 compared to the same period in the previous year. 

I was required to make formatting changes that would make the worksheet easier to read and ensure the requested analysis results stand out. In addition, I was asked to create formulas that had to: 
	•	Produce customized quarter-one monthly totals across two business years using the SUMIF function.
	•	Calculate the percentage difference for each month in quarter 1, 2023, from the same period in 2022.
	•	And use a logical function to test the order value and display the correct tax amount.
This reading provides you with a step-by-step guide for identifying these results. It also includes screenshots that you can compare. 

step 1 - Download the File

The sheet contained sales information for specific products spread over two years. It included wholesale and retail prices for each product and the numbers sold. You had to reformat information so that the worksheet showed only the required data and displayed it effectively.

![SOXslFARRKa16nIOrIc_zg_8a342cecab754a1d95b9010f058b08e1_image](https://github.com/user-attachments/assets/4c85dcf6-cf93-4bce-9059-cc86f7eba9f3)

Step 2 - Add and format headings.

The first task was to widen column A as it was not wide enough to display the month names in cells A12 to A14 correctly. By dragging or double-clicking the vertical line between the initial letters identifying columns A and B, it was possible to resize the column.  	You then added a new blank column to the left of column E. Column E was titled Product ID. When inserting columns, it is important to remember that the new column is added to the left of the cursor position. You highlighted column E and then chose Insert column from the cells group on the Home ribbon or the right-click shortcut menu.

![UHjYgGSbRAavO_ESKwJrAg_37025164c2324bcd99d0bbd8d356eee1_image](https://github.com/user-attachments/assets/41dad1cd-83ca-4524-8185-bb94b935755b)

Next, you selected cell A4 and typed the heading TOTAL Q1 SALES. Then you selected cell A10 and typed the heading Q1 MONTHLY TOTALS.

![yD6son7-S1-iiOntstIEqQ_dcf76521a25a40388203a5eb4dda5ae1_image](https://github.com/user-attachments/assets/58fb53b2-9b22-4a97-a818-5ebaff586049)

When the heading had been added to A4 and A10 you applied a range of formatting choices to ensure that the headings had impact. The quickest approach was to apply the formatting manually to cell A4 and then use the Format painter feature to copy the same look to cell A10. 	With the heading in A4 selected, you used the Font and Size dropdown choices to adjust the appearance and size of the text. In the same Font section, you selected the Bold option to bold the text. Then you used the Fill color choice to change the background color of the cell. 	The Merge & Center choice is in the Alignment section. This option helps to make headings appear professional by centering them above the table of information they relate to.  	You began by typing headings in the cell at the left edge of the area that the heading had to be centered in. Then you highlighted from cell A4 to the right edge. You selected the Merge & center button to merge the selected cells into one cell and display the heading in the center.  	The Format painter feature is a useful tool to copy formats from one cell to another quickly. It copies the font, color, and Merge & center settings. 	You positioned the cursor on cell A4, which was the cell that had the formatting you wished to copy. Then you selected the Format painter button. When the mouse pointer assumed a paintbrush shape, you selected cell A10 to copy the formatting.

![Z9KjfkEFT-mtGExDuIpXEg_0361e0f280c0466d906c4d1a0cde11e1_image](https://github.com/user-attachments/assets/17ec3815-6ae0-43ed-b72c-8ff9a0e5072f)

The headings in B5, C5 and D5 also needed to stand out from other content. You selected these cells and then applied Bold formatting and selected the Wrap Text choice to position the headings correctly in the cells. You then used the Format painter to apply the same formatting to B11, C11 and D11. 

![cjNCDmopTZ60b2a1ij_xCg_34c95fa9486f4cbf90a367273d627fe1_image](https://github.com/user-attachments/assets/5e70663d-c9b2-41ff-a8f5-d37d99649d57)



Step 3 -  Customize and reorganize how the data is displayed.

1. The entries in column G were in block capitals but you were asked to change the case. In cell H2, you created a formula using the PROPER function to copy the product name in cell G2 
2. The PROPER function is one of a collection of functions that can be used to change the case of text. It will format text as lowercase with a capital at the beginning of each word. In this worksheet, the correct syntax for this formula is: =PROPER(G2)
3. When this formula was applied, the result in cell H2 was Mountain Bikes.

![n0QCBuDIQ4mVs6aAmtfO9g_01cecf3e8b5349e8aaf3f735fdb01fe1_image](https://github.com/user-attachments/assets/29361def-02d3-4ae7-8ded-568f5c07c994)

This formula had to be copied down column H using the Autofill feature. You first positioned the cursor on cell H2. There was a block of data to the left in column G, so you could use the double-click shortcut on the bottom right corner of the cursor to use the Autofill shortcut to copy the formula down column H. 

Once the formula was copied down column H and had generated results, the formulas were no longer necessary.

You selected the block of results, chose Copy on the Clipboard section of the Home ribbon, and then selected Paste Values from the dropdown on the Paste button. These options would also have been available on the right-click shortcut menu.

Once the formulas had been removed, you deleted column G by selecting the column and then choosing the Delete option from the cells section of the Home ribbon or from the shortcut right-click menu.

![HZ3YHGBnRPWzuN137gwUUw_15e6012bf6c14c9db4a04d3bc72edde1_image](https://github.com/user-attachments/assets/56147c4a-8659-4088-af64-270c661da5d0)

1. The block of sales data had to be sorted so that the row order would be suitable for the monthly total calculations required in a later step. The block had to be sorted by date oldest to newest without sorting the data in columns A to D. The presence of a blank column, column E, would normally prevent this from happening if the data is sorted using the Quick sort shortcut choices in the Data ribbon.
2. However,  you ensured that Excel would sort the correct content by highlighting the data before sorting it. If you were using a standard keyboard, you could have positioned the cursor on cell F2 and then used the Ctrl+Shift+End key combination to highlight the correct block of data quickly.
3. You selected the Sort choice on the Data ribbon because the data was already highlighted. The Sort dialog should automatically have been aware that row one contained headings. In the Sort By drop-down, you selected Order Date, and in the Order drop-down, Oldest to Newest.

![SLaivhRoQbOJfpmylihuUg_7d72e19126d44e4c9c041de0908940e1_image](https://github.com/user-attachments/assets/d836f8d0-55e8-456a-9d03-46bfa2a5ca91)

1. Some of the data was not relevant for the summary required so you highlighted column F and selected the Hide and Unhide choice on the Format dropdown in the Font section of the Home ribbon. Alternatively, you may have used the right-click shortcut menu to hide the column quickly. You repeated this process for columns S to Y
2. If there is data in a worksheet that does not need to be displayed, then hiding columns removes the content from view without deleting it. It is important that you remember that this is not a security measure, as the columns can easily be unhidden. However, it is a useful technique when screens are shared in presentations or meetings. 

![V4utk3rTRveana2vrYKMpw_053d687044b14b12a9e5665e38cc73e1_image](https://github.com/user-attachments/assets/3a7bf0af-2f84-4599-bd50-4c9a3f6e2b09)

1. To make reading the data a smoother process, you were asked to freeze both rows and columns on the screen.
2. You positioned the cursor on cell G2 and selected the View tab to display the ribbon. You opened the Freeze dropdown and selected the Freeze Panes option. Columns A to E and row 1 which were above and to the left of the cursor, were now stay frozen on the screen. 
3. Remember that, with Freeze Panes, the position of the cursor is used to determine the areas of the screen that should remain static.
![PnKMjIRgTlWATWrA-zBcsQ_35b7353ae69d4025a5aa40b41080b9e1_image](https://github.com/user-attachments/assets/9799c29a-9ab5-4361-9c0f-e4fde7c53de0)


Step 4: Use formulas to create new row information.

1. You were asked to create a formula in K2 using MONTH and a formula in L2 using YEAR to extract the two component parts of the date in J2. These formulas also needed to be copied down as far as row 246.	
2. The MONTH and YEAR functions are in the Date and Time category of functions. It will extract the stated element from the cell entry in J2, which is formatted as a date. 
3. The syntax for the formula in K2 was:       =MONTH(J2)
4. The result should be 1.


![up2i_zlPRoWLUcxju8U9yg_f8fd323ca71f4c328a8867f36089a3e1_image](https://github.com/user-attachments/assets/de58cdc2-736f-4f2f-a2cd-09596d52e651)

The syntax for the formula in L2 should be:       =YEAR(J2)
The result should read 2022.


![FkL2qaK8RmycbgW-QUX8Fg_2a7699d96ba84c95ac801df30f70f3e1_image](https://github.com/user-attachments/assets/1c6773ac-9e0b-4822-8d66-33c919cad36f)


You then copied down the two formulas using the Autofill double-click shortcut or Copy and paste.


![mp3e0XHZREWKpfAYlGRYaw_c999dc70181d4e48a8c07c6f297fd3e1_image](https://github.com/user-attachments/assets/e8586224-f89a-4619-8461-486d7428bc1f)


In P2, you created a standard multiplication formula that multiplied the retail price by the order quantity. You then copied the formula using Autofill or Copy and paste.

The formula in P2 should read:      	=N2*O2
The result should be 2,400.


![qqgdrztSR1qpXecHQJIIWg_fbd79284939f45e8b9937cd6c736c0e1_image](https://github.com/user-attachments/assets/68e2ae4a-71d2-437d-b969-fd2372a21524)


In cell Q2, you created a formula using an IF function that calculated if tax was due on the amount in P2. The IF function had to check if the amount in P2 was over 2000. If it was, then the amount in P2 had to be multiplied by 5%. If it was not, then cell Q2  should display a 0. 

The IF formula in P2 should read:         =IF(P2>2000,P2*5%,0)

Here the Value if true action is a formula embedded in the larger logical formula. The percentage calculation is processed because the logical test for the IF returns a value of TRUE. It is possible to have calculations as both the Value if true and the Value if false actions. 

The result of this formula should be 120 which is 5% of the value in P2.


![LZ8GeZ2XQn2hCL5y7EvXeg_d9eeeecd7ad542829046cc3fb21728e1_image](https://github.com/user-attachments/assets/e8eb7fca-c422-403f-b8ac-6e994992bf69)


Step 5: Create formulas to calculate and compare the profit margin across two years.

In cell B6, you created a SUMIF  formula to sum the sales values for 2022. The sales values were in the range R2 to R246. The criteria range was the range  L2 to L246. You then created a similar formula in cell C6 with the same cell ranges but changed the criteria to 2023.

The formula in B6 should read:	=SUMIF(L2:L246,2022,R2:R246)
The result in B6 should be $330,500.


![fej1wu46Tw-8MBcp2RYekw_fa9e04e4b0c942b7b1fd842939b58ce1_image](https://github.com/user-attachments/assets/8eb2f75d-caf1-4419-b80d-b7fa5d2fa863)



The formula in C6 should read:         =SUMIF(L2:L246,2023,R2:R246)
The result should be $453,830.

![iRChmJAlRp2M9p8lSyZiKw_c50e7759e80e4c0a929bf0391bc831e1_image](https://github.com/user-attachments/assets/0ea9f5df-9b7c-4b2c-abe7-8db2297178d2)



In cell B12 you created a SUMIF to sum the range R2 to R103 if there was the number 1 in the criteria range K2 to K103. You also added dollar signs to the R and K cell references so that the formula could be copied down.

Rows 2 to 103 contained the entries for 2022 because the data had already been sorted in date order. To obtain a total for only the January 2022 entries, the SUMIF formula used a criteria range of K2 to K103, and a sum range of R2 to R103. 
	You had already created the entries in column K using the MONTH function to extract the month number. Asking Excel to match criteria 1 meant that it only included entries for January in the total. (The dollar signs added to the criteria range and sum range cell references were preparation for the next task which was to copy the formula.)

The formula in B12 should read:  	=SUMIF($K$2:$K$103,1,$R$2:$R$103)
The result is $101,595.


![gjwIaPGGRt6Ed8M0ZahrJw_b24db882b0864b15936267c8b945b3e1_image](https://github.com/user-attachments/assets/d5a0d3ea-b67c-415a-930f-497c803579bf)



You copied the formulas from cell B12 into cells B13 and B14. In the B13 copy you changed the criteria to 2 and in the B14 copy changed the criteria to 3.

The formula in B13 should read:  	=SUMIF($K$2:$K$103,2,$R$2:$R$103)
The result should read $113,445.

The formula in B14 should read:  	=SUMIF($K$2:$K$103,3,$R$2:$R$103)	
The result should be $115,460.


![-lbqR0MoReO2DK1w4o6zIg_55bf3694cd934dadbea23d92a4fcd6e1_image](https://github.com/user-attachments/assets/72ed4400-d164-4512-aedf-ba9dc06f9aee)


In cell C12  you created a formula using  SUMIF. This formula summed the range R104 to R246 if it said 1 in the range K104 to K246. You added dollar signs to the R and K cell references.

Rows 104 to 246 contained the entries for 2023 because the data had been sorted in date order. To obtain a total for the January 2023 entries, the SUMIF formula used a criteria range of K104 to K246, the cells holding the month numbers, and a sum range of R104 to R246. 

Matching criteria 1 meant that Excel would only include entries for January in the total. The dollar signs added to the criteria range and sum range cell references allowed for the formula to be copied down. 

The formula in C12 should read:      =SUMIF($K$104:$K$246,1,$R$104:$R$246)
The result should be $143,555.


![Q_La0AUvTrOewCy9itrJ8Q_c87144dd4e1d4590b10b310801f863e1_image](https://github.com/user-attachments/assets/4c5ee3e7-7e4f-4dbd-8762-b38a98633cd0)


You then copied the formula to C13 and C14. In the C13 copy, you changed the criteria to 2, and in the C14 copy, you changed the criteria to 3.

The formula in C13 should read:  	=SUMIF($K$104:$K$246,2,$R$104:$R$246)	
The result should be $145,535.
	
The formula in C14 should read:  	=SUMIF($K$104:$K$246,3,$R$104:$R$246)
The result should be $164,740.


![e_bfRCLJR0-Zs-C6ABWAQg_85d10791f05344d8a195dcd6e27f89e1_image](https://github.com/user-attachments/assets/4bed4e6e-c688-4741-84fd-fa0673cd36dc)


You created a Percentage difference formula in D6 which showed the percentage by which sales increased in 2023. To determine the percentage difference between the results for 2022 and 2023, the total for 2022 first had to be subtracted from the 2023 total. The result had then to be divided by the result for 2022. This formula needed parentheses since the subtraction had to be done first. The cell was already formatted as a percentage, so the result displayed correctly.

The formula in D6 should read:  	=(C6-B6)/B6	
The result is 37.32%.



![7R2gwp69RqmJayBPZPQPgA_d98433cf3dcb4494b2fea2231be145e1_image](https://github.com/user-attachments/assets/d05c2f3f-4c54-48b6-90bf-1b4ff2b9c578)



You created a similar formula in D12 and copied the calculation in D12 down to D14.	

The formula in D12 should read: 	=(C12-B12)/B12	
The result should be 41.30%.	

The formula in D13 should read: 	=(C13-B13)/B13	
The result should be 28.29%.

The formula in D14 should read:		=(C14-B14)/B14	
The result should be 42.68%.


![HHwwHAK5THqk4FfFfHm_6Q_19b628dd28d040e498d85a3716eb0ee1_image](https://github.com/user-attachments/assets/73579432-3a1f-4efc-a670-890396d4f1b9)


Conclusion 
In this exercise, i was tasked with using a variety of formatting skills and with creating a range of formulas to create data columns in a spreadsheet and calculate customized totals.
I transformed the standard sales data into a data summary that could be used to inform and drive business decisions. 
