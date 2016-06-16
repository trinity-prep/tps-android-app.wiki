# ScheduleSetter.java
## Created by Dominic Martinez on 6/13/2016.
 
### Constructors:
       ScheduleSetter (Activity mainActivity //pass on MainActivity in order to set schedule text)
### Methods:
       public String fetchXML() {
           Returns letter A-F corresponding to current day type
           Returns null if no day is found
           Logs error message if unable to connect and returns null
       }
 
       public void startRefreshThread() {
            If another refresh thread is not currently running, starts a refresh thread
            Every time there is a minute change, if dayType != null && !running && inMain, re-run setSchedule
       }
 
       public void setSchedule(String dayType) {
           Depending on application settings, calls setScheduleMS(dayType) or setScheduleUS(dayType)
           Sets schedule_text to an error if preferences are invalid
       }
 
       private void setScheduleUS(String dayType) {
           Given a valid day type, sets schedule_text to the current period for Upper School
           If between periods, outputs "Going from (period1) to (period2)
       }
 
       private void setScheduleMS(String dayType) {
           Given a valid day type, sets schedule_text to the current period for Middle School
           If between periods, outputs "Going from (period1) to (period2)
      }
 
       private String parseXML(XMLPullParser myParser) {
           Given an XMLPullParser connected to the calendar XML feed, finds current day type
           If day type for current day found, outputs day A-F. Otherwise, outputs null
       }
 