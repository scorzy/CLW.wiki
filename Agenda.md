# Agenda

Things to put before TEXT:

**calendars_ids nums**     
    numbers of calendar, see launcher for it.

**future nums**     
    maximum days in future for retrieve events

Things to put after TEXT:

**agenda** (what) (number)     
    what is an information about an event, number is the event number, events are ranked from closer to farther

what can be:

for beginning of events:

*     dt_start_num  day of month
*     dt_start_day_short short day name
*     dt_start_day_long long day name
*     dt_start_mounth number of mounth, starting with zero
*     dt_start_hh hour, 24h format
*     dt_start_mm minute
*     dt_start_custom see below
*     dt_start_hm hh:mm only showed for non-all-day events

for ending of events (description are the same as above):

*     dt_end_num
*     dt_end_day_short
*     dt_end_day_long
*     dt_end_mounth
*     dt_end_hh
*     dt_end_mm
*     dt_end_hm
*     dt_end_custom

for custom date see this: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html