  For our design we decided to take a unique approach for making our objects interact. Since we couldn't figure out how to detect different colors and get inputs from the VGA after about a week of researching and trying we thought we'd use our background in OOP. So, we set up a layer underneath the VGA that held what pixels were impassable in a 2D array that could be called at anytime. This 2D array led to longer compile times but was definitely less buggy than the other groups we talked to (Ross's group and Ricky's group). The 2D array is set up in the Architecture block such that:
>  type T_2D is array (250 downto 0, 250 downto 0) of integer; 

>  signal a : T_2D;

 And the values are set along with the pixels being set in the **draw** process in the *a* array
> if (( hPos >= 9 and hPos <= 13) AND ( vPos >= 9 and vPos <= 221)) then  

> 			  for X in 9 to 13 loop
> 				for Y in 9 to 221 loop
> 					a(X,Y) <= 1;
> 				end loop;
> 				end loop;
> 			       RGB <= "010";

  These values from the *a* array are used to check to see if the red block is in contact with any of the boundaries, the code for that is found in our **moveBlock** process and looks like:
> if (( KEYS = '1') and (not( a(x1,y2) = 1)) and (not( a(x2,y2) = 1))) then

> 				y1 <= y1 + 1;
> 				y2 <= y2 + 1;	

