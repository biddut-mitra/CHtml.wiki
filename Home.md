Welcome to the CHtml wiki!
/*
ver 3.28
Part I - Fromat of the HTML
===========================

HTML Data Section Format

1. Data Section Begins With <!-- 
Note  
	+the __HTML_DATA_BEGIN__ has to be with same line with <!--
	+the data section may appear anywhere in the HTML file but before replacement context


2. Variables in the Data Section has the following format
    __HTML_VARIABLE__::Notes on the variable 
	__NAME_GOES_HERE:: Customer name

3. Data Section ends with __HTML_DATA_END__--> must appear alone
   the __HTML_DATA_END__ may appear on the same line as -->


Example
    <!--  __HTML_DATA_BEGIN__
    __CUSTOMER_NAME__:: Customer name
    __CUSTOMER_ADDRESS__:: Customer address
    __HTML_DATA_END__-->

HTML Body Format
4. Use the variable names declared in step #2 anywhere in the HTML file. 
Must appear exactly as it is described in #2
Example

    Customer: __CUSTOMER_NAME__<br>
	Address : __CUSTOMER_ADDRESS__<br>


ADVANCED
========
Looping/Iteration
------------------

5. To have a repeat block of HTML can be achieved by the command 
<!-- __HTML_REPEAT_START__ -->.

6. Followed by <!-- RepeatBlockId1::__HTML_REPEAT_ID__-->. 
RepeatBlockId will be used to identify the repat block by 
the repeat block handler method described below in the PART II. 

7. Then the HTML block.

8. The repeat block ends with <!-- __HTML_REPEAT_STOP__ --> 



PART II - The handler
=====================

9. Derive a class based on CHtml

   Eg.
      class MySQLHtml: public Chtml
	  {
	      public:
		  void InitiateVars();//override base virtual method
		  }

10. Override InitiateVars(). In this method assign all the variables with the default replace values.
Example.
        
         Append("__Author__","Aftab Jahan Subedar");

    

ADVANCED - For repeat blocks
===========================

11. Override the Repeater(string repeat_id) and call repeater block accordingly.

   Eg.
      class MySQLHtml: public CHtml
	  {
	      public:
		  void InitiateVars();//must have even if its empty
		  void Repeater(string repeat_id);//repeat handler
		  }

  	if(repeat_id==string("Explorer"))
	{ 
		  //list the files and directories
		  Comment("We are in explorer, processing repeat_id");

		  //minimum requirement for Repeater method
		  bool NotBottom=true;

		  InitRepeat(repeat_id);//just store the repeat location for this loopid
		  while(NotBottom && NextLine()) 
		  {
				 PreRepeat();//Check if its a repeat command
				 if(IsBottomRepeat())//we have reached the bottom of HTML_REPEAT_STOP
				 {

					 NotBottom=false;
				 }
				 PostRepeat();//replace any variable in buffer if we find any
		  }

	 	  return;
	 }

	if(repeat_id==string("Loginfo"))
	 {
		//sql_query="SELECT DATE_FORMAT(LoggedFrom,'%a %b %D %Y %H:%M:S'),LoggedFrom  FROM WebLogging";
		sql_query="SELECT LoggedFrom  FROM WebLogging";
		//sql_query+=" WHERE User='"+strWhereUser+"'";
		//sql_query+=" WHERE User='"+strWhereUser+"' ORDER BY LastProcessedOn DESC";
		sql_query+=" WHERE EMail='"+strWhereUser+"' AND MONTH(NOW())=MONTH(LastProcessedOn) AND YEAR(NOW())=YEAR(LastProcessedOn) ORDER BY LastProcessedOn DESC";
		//out <<"<!--"<<str.c_str()<<"-->"<<endl;

		out << "<!-- SQL: "<< sql_query.c_str()<<" -->"<<endl;
		out << "<!-- RepeatID: "<< repeat_id.c_str()<<" -->"<<endl;
		PrintRecords(repeat_id.c_str());
		return;
	 }
	    
12. Calling/Using

  i.  instantiate an object of type CHtml with constructor x("result.html") marker container
  ii. int stage=ReadDatablock
  iii. Call DocTypeOut () if required
  iv.call x.Append(xxx)
  v. Process(stage)
  Walla




Algorithm
=========
  open html in/out file
  load the data structure
  if data structure empty
     just print the html
     close file
	 return
  endif
  while .not. eof
     readline into s
	 if data structure
	     Populate data store
     endif
  endwhile
  while .not. eof
     readline into s
	 if command 
	    DoCommand(command)
	 else
	    Replace(s)
		Print(s)
	 endif
   endwhile
   close in/out files


