//Here, every even array position in freeTime stores a start time that matches, and every odd array position stores the "end" time. So, as an example, $freeTime[0]->first match start time, and $freeTime[1]->first match end time. The actual value stored at these locations is the bit position (from 0-167). When divided by 24, the int value will give you the day and modulus 24 will give you the hour. I use these values to display on screen.

//As a side note - booking for an instructor is more difficult because the concept of saved appointments will affect the instructors availabilities. It also means that when you are picking a free time, the week you are looking at has to be indicated to actually display the times that are already booked (for that week). I have thought of a solution but may take some time to implement it. 

//Finding time for two students to get together is slightly easier as the time students agree to get together does not have to be removed from their free time. So the concept of "the week you are looking at" does not have to be applied. The algorithm can just check available times that match for the established schedule and the students can then figure out whether or not it is possible to actually meet based on their other plans. In short the below code can be used for finding a buddy as well.


**There is a scroll bar on the code below**
*-feel free to add comments or ideas*



        $user = Auth::user(); //Get current user
        $userSchedule = $user->schedule->freetime;
        
    	$instrSchedule =  User::where('name', '=', request('instructor'))->first()->schedule->freetime;
        
        $availMatch = array();
        
        
        $freeTime = array();
        $index = 0;

        $strlen = strlen($userSchedule);
        for($x = 0; $x < $strlen; ) //itterates through each character in the bit string
        {
            $userBit = substr($userSchedule, $x, 1);
            $instrBit = substr($instrSchedule, $x, 1);

            if(($userBit == 1) && ($instrBit==1))
            {
                $freeTime[$index] = $x;
                $index ++;
                while((($strlen-$x) != 1) && ($instrBit==1 && $userBit==1))
                {
                    $x++;
                    $userBit = substr($userSchedule, $x, 1);
                    $instrBit = substr($instrSchedule, $x, 1);
                }
                $freeTime[$index] = $x;
                $index ++;
                $x++;
            }
            $x++;
        }
        
        $weekDay = array("Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday");
        $weekHour = array("12 am", "1 am", "2 am", "3 am", "4 am", "5 am", "6 am", "7 am", "8 am", "9 am", "10 am", "11 am", "12 pm", "1 pm", "2 pm", "3 pm", "4 pm", "5 pm", "6 pm", "7 pm", "8 pm", "9 pm", "10 pm", "11 pm");

        $freeTimeLen = count($freeTime);
        for($z = 0, $i = 0; $z < $freeTimeLen; $i++)
        {
            $availMatch[$i] = $weekDay[intval($freeTime[$z] / 24)] . " " . $weekHour[$freeTime[$z] % 24] . " - " . $weekHour[$freeTime[$z+1] % 24];
            $z+=2;
        }