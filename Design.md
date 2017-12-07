  For our design we decided to take a unique approach for making our objects interact. Since we couldn't figure out how to detect different colors and get inputs from the VGA after about a week of researching and trying we thought we'd use our background in OOP. So, we set up a layer underneath the VGA that held what pixels were impassable in a 2D array that could be called at anytime. This 2D array led to longer compile times but was definitely less buggy than the other groups we talked to (Ross's group and Ricky's group). The 2D array is set up in the Architecture block such that:
>        type T_2D is array (250 downto 0, 250 downto 0) of integer; 
>        signal a : T_2D;

 And the values are set along with the pixels being set in the **draw** process in the *a* array. The first line is defining which pixels to set to green and the for loops are populating our array *a* with 1s
>          if (( hPos >= 9 and hPos <= 13) AND ( vPos >= 9 and vPos <= 221)) then  
> 			  for X in 9 to 13 loop
> 		          for Y in 9 to 221 loop
> 		               a(X,Y) <= 1;
> 			  end loop;
> 			  end loop;
> 		 RGB <= "010";

  These values from the *a* array are used to check to see if the red block is in contact with any of the boundaries, the code for that is found in our **moveBlock** process and looks like:
>               if (( KEYS = '1') and (not( a(x1,y2) = 1)) and (not( a(x2,y2) = 1))) then
> 				y1 <= y1 + 1;
> 				y2 <= y2 + 1;	

  Our reset is also set up inside of our **moveBlock** process and just resets the x1, x2, y1, y2 back to the original values after the reset switch is equal to 1
<br/>
The win condition consists of drawing a yellow square, setting the values inside of that square to 2 in the array, and checking for the 2, then on top of all of that writing in a smiley face to let the user know they've won. This all happens in the **moveBlock** process as well:

> 		elsif ((hPos >= 200 AND hPos <= 220) and (vPos >= 200 AND vPos <= 220)) then
> 		  for X in 200 to 220 loop 
> 		  for Y in 200 to 220 loop
> 			a(X,Y) <= 2;
> 		  end loop;
> 		  end loop;
> 		RGB <= "110";
> 				
> 		  else
> 			RGB <= "000";
> 		end if;
> 					
> 		if  (a(x2,y2) = 2) then 
> 			if (((hPos >= 240 and hPos <= 250) AND (vPos >= 240 and vPos <= 250)) or 
> 			    ((hPos >= 300 and hPos <= 310)and(vPos >= 240 and vPos <= 250)) or
> 			    ((hPos >= 230 and hPos <= 320)and(vPos >= 260 and vPos <= 264)) or
> 			    ((hPos >= 230 and hPos <= 240)and(vPos >= 254 and vPos <= 260)) or
> 			    ((hPos >= 310 and hPos <= 320)and(vPos >= 254 and vPos <= 260)))then
> 		RGB <= "011";
And finally, you'll need a clock to run everything so that everything refreshes correctly and moves a manageable speed, we got most of the code for this from the Blink lab but ours looks like:
>      Prescaler: process (clk25)
>      begin  
> 	     if clk25'event and clk25 = '1' then  
> 		     if counter < "1011111010111100001000" then
> 				counter <= counter + 1;
> 		     else
> 				CLK_1Hz <= not CLK_1Hz;
> 				counter <= (others => '0');
> 		     end if;
> 	     end if;
>      end process Prescaler;

Our top level block diagrams are found in our files section