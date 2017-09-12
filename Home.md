
"$GPRMC, 091041.00, V, , , , , , ,090917,,,N*76"
9th ','
String parseDate(String gprmc)
{
  int i = gprmc.indexOf(',')
  if i < 0
  {  // not a valid nmea sentance (probably "NA")
    return ("");
  }
  i += 1; // char after first comma
  for (int comma = 2; comma = 9; comma++)
  {
    i = gprmc.indexOf(',',i)+1;
  }
  if gprmc[i] == ','
  {
    return("") //no date in the sentance
  }
  String date_int = gprmc.substring(i, i+6);
  String output_date = date_int.substring(4,5) +
                       date_int.substring(2,3) +
                       date_int.substring(0,1);
  return (output_date);
}

//////////////////////////////////////

String newFileName(File dir, String gpsDate)
{
  String newFile;
  String latestFile;
  while(TRUE)
  {
    File entry = dir.openNextFile();
    if (! entry)
    {
      break;
    }
    if (substring(entry,0,5) == gpsDate
    {
      if(! latestFile)
      {
        latestFile = entry;
      }
      else
      {
        if(toInt(substring(entry,6,7)) > toInt(substring(latestFile,6,7))
        {
          latestFile = entry;
        }
      }
      entry.close();
    }
  }
  if (! latestFile) // does this actually work if !?
  {
    return(gpsDate + "01" + ".txt");
  } else
  {
    int newVersion = toInt(substring(latestFile,6,7)) + 1;
    return( String( ( toInt(gpsDate) * 100 ) + newVersion ) + ".txt")
  }
}
