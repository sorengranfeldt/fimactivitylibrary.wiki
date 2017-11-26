# Code Run samples
This page has different samples for the [Code Run](Code-Run) activity.

## Set DisplayName for user
Sets the DisplayName by concatenating FirstName and LastName handling any empty values in either. You specify {"[//Target/FirstName](__Target_FirstName)"} and {"[//Target/LastName](__Target_LastName)"} as parameters and set Destination to be {"[//Target/DisplayName](__Target_DisplayName)"}.

{code:c#}
using System;
using System.IO;

public class FIMDynamicClass
{

    public object FIMDynamicFunction(object firstname, object lastname)
    {
return string.Format("{0} {1}", firstname == null ? "" : firstname.ToString().Trim(), lastname == null ? "" : lastname.ToString().Trim()).Trim();
    }

}
{code:c#}

Screenshot of the Code Run workflow that sets Displayname with the code above
![](Code Run samples_http://download-codeplex.sec.s-msft.com/Download?ProjectName=fimactivitylibrary&DownloadId=608398)

## Generate an account name from DisplayName
Very simple sample that generates an account name from the displayname passed. There is no normalization or verification of duplicates but the sample just shows how you could generate an accountname. You specify {"[//Target/DisplayName](__Target_DisplayName)"} as the only parameter and set Destination to be {"[//Target/AccountName](__Target_AccountName)"}.

{code:c#}
using System;

public class FIMDynamicClass
{
            public static object FIMDynamicFunction(object displayName)
            {
                string accountName = null;

                if (displayName == null)
                    return null;

                string[]() el = displayName.ToString().Split(' ');
                switch (el.Length)
                {
                    case 1:
                        accountName = el[0](0)(0)(0)[0](0)(0)(0).ToString() + el[0](0)(0)(0)[1](1).ToString();
                        break;
                    case 2:
                        accountName = el[0](0)(0)(0)[0](0)(0)(0).ToString() + el[1](1)[0](0)(0)(0).ToString();
                        break;
                    default:
                        accountName = el[0](0)(0)(0)(0)[0](0)(0)(0)(0).ToString() + el[1](1)[0](0)(0)(0)(0).ToString() + el[2](2)[0](0)(0)(0)(0).ToString();
                        break;
                }

                return string.Format("{0}", accountName);
            }

}
{code:c#}

## Create a home directory for user
Very simple example of a workflow that creates a homedirectory for the user hit by the workflow. For this sample, you specify {"[//Target/AccountName](__Target_AccountName)"} as the only parameter and set Destination to be {"[//WorkflowData/CreateResult](__WorkflowData_CreateResult)"} (result is of no use in this sample).

{code:c#}
using System;
using System.IO;

public class FIMDynamicClass
{

    public object FIMDynamicFunction(object accountname)
    {
      System.IO.Directory.CreateDirectory(@"C:\Temp\"+accountname);
        return "OK";
    }

}
{code:c#}
Screenshot of the Code Run workflow that creates a home directory with the code above
![](Code Run samples_http://download-codeplex.sec.s-msft.com/Download?ProjectName=fimactivitylibrary&DownloadId=606683)

## Returning a date
Sample code for returning a date for updating, i..e EmployeeEndDate to current date/time. For this sample, you could set Destination to be {"[//Target/EmployeeEndDate](__Target_EmployeeEndDate)"}. This code expects no parameters.

{code:c#}
using System; 

public class FIMDynamicClass 
{ 
  public string FIMDynamicFunction() 
  { 
    return DateTime.Now.ToString("yyyy-MM-ddTHH:mm:ss.000"); 
  } 
}
{code:c#}

## Simple switch/case returning a string
This code uses a standard switch/case statement to return a employee description based on the input employee type parameter 'employeeType'. For this sample, you could set Destination to be {"[//Target/EmployeeDescription](__Target_EmployeeDescription)"} (EmployeeDescription attribute is a custom). 

{code:c#}
using System;

public class FIMDynamicClass
{
    public string FIMDynamicFunction(string employeeType)                 
    {
        switch (employeeType.ToUpper())
        {
            case "E":
            case "EXT":
            case "EX":
                return "External";
            case "CO":
                return "Contractor";
            case "P":
                return "Part time employee";
            case "FT":
                return "Full time employee";
            default:
                return "";
        }
    }
}
{code:c#}

## Normalizing strings
This piece of code removes special-characters and accents from the Latin alphabet. This is especially useful when you need to normalize names. The character list can be altered as you wish, and be aware that the example also removes numbers from the string. You can add other alphabets if needed. 

Given this string:
"0123456789abcdefghijklmnopqrstuvxyzABCDEFGHIJKLMNOPQRSTUVXYZ´`+?=})]([/{&%¤$@!½§|¨^~'**/-,;.:'**<>æøåÆØÅöÖôÔõÕäÄâÂãÃáàÀÁóòÓÒéèÈÉËëíìÍÌïÏîÎùúÙÚüÜûÛýÝÿ-_"

The method will return:
"abcdefghijklmnopqrstuvxyzABCDEFGHIJKLMNOPQRSTUVXYZaeoeaaAeOeAaoeOeoOoOaaAaaAaAaaAAooOOeeEEEeiiIIiIiIuuUUueUeuUyYy"

{code:c#}
using System;
using System.Text.RegularExpressions;
using System.Globalization;
using System.Text;

public class FIMDynamicClass
    {
        public string FIMDynamicFunction(string InputString)
        {

            return Normalize(InputString);
        }

        public static string Normalize(string strMessage)
        {

            if (!String.IsNullOrEmpty(strMessage))
            {
                //Letters
                strMessage = Regex.Replace(strMessage, "[\u00E9\u00E8\u00EA\u00EB](_u00E9_u00E8_u00EA_u00EB)", "e");      
                strMessage = Regex.Replace(strMessage, "[\u00C9\u00C8\u00CB\u00CA](_u00C9_u00C8_u00CB_u00CA)", "E");     
                strMessage = Regex.Replace(strMessage, "[\u00E1\u00E0\u00E2\u00E3](_u00E1_u00E0_u00E2_u00E3)", "a");     
                strMessage = Regex.Replace(strMessage, "[\u00C0\u00C1\u00C2\u00C3](_u00C0_u00C1_u00C2_u00C3)", "A");     
                strMessage = Regex.Replace(strMessage, "[\u00C4\u00C5](_u00C4_u00C5)", "Aa"); 
                strMessage = Regex.Replace(strMessage, "[\u00E4\u00E5](_u00E4_u00E5)", "aa");   
                strMessage = Regex.Replace(strMessage, "[\u00C6](_u00C6)", "Ae"); 
                strMessage = Regex.Replace(strMessage, "[\u00E6](_u00E6)", "ae");   
                strMessage = Regex.Replace(strMessage, "[\u00D9\u00DA\u00DB](_u00D9_u00DA_u00DB)", "U"); 
                strMessage = Regex.Replace(strMessage, "[\u00F9\u00FA\u00FB\u00B5](_u00F9_u00FA_u00FB_u00B5)", "u"); 
                strMessage = Regex.Replace(strMessage, "[\u00DC](_u00DC)", "Ue"); 
                strMessage = Regex.Replace(strMessage, "[\u00FC](_u00FC)", "ue");  
                strMessage = Regex.Replace(strMessage, "[\u00F2\u00F3\u00F4\u00F5](_u00F2_u00F3_u00F4_u00F5)", "o"); 
                strMessage = Regex.Replace(strMessage, "[\u00D2\u00D3\u00D4\u00D5](_u00D2_u00D3_u00D4_u00D5)", "O");     
                strMessage = Regex.Replace(strMessage, "[\u00F6\u00F8](_u00F6_u00F8)", "oe"); 
                strMessage = Regex.Replace(strMessage, "[\u00D6\u00D8](_u00D6_u00D8)", "Oe");   
                strMessage = Regex.Replace(strMessage, "[\u00EC\u00ED\u00EE\u00EF](_u00EC_u00ED_u00EE_u00EF)", "i"); 
                strMessage = Regex.Replace(strMessage, "[\u00CC\u00CD\u00CE\u00CF](_u00CC_u00CD_u00CE_u00CF)", "I");     
                strMessage = Regex.Replace(strMessage, "[\u0161](_u0161)", "s"); 
                strMessage = Regex.Replace(strMessage, "[\u0160](_u0160)", "S");  
                strMessage = Regex.Replace(strMessage, "[\u00DF](_u00DF)", "ss"); 
                strMessage = Regex.Replace(strMessage, "[\u00F1](_u00F1)", "n");  
                strMessage = Regex.Replace(strMessage, "[\u00D1](_u00D1)", "N");  
                strMessage = Regex.Replace(strMessage, "[\u00E7](_u00E7)", "c");  
                strMessage = Regex.Replace(strMessage, "[\u00C7](_u00C7)", "C"); 
                strMessage = Regex.Replace(strMessage, "[\u00FF](_u00FF)", "y");  
                strMessage = Regex.Replace(strMessage, "[\u0178](_u0178)", "Y");  
                strMessage = Regex.Replace(strMessage, "[\u017E](_u017E)", "z");  
                strMessage = Regex.Replace(strMessage, "[\u017D](_u017D)", "Z");  
                strMessage = Regex.Replace(strMessage, "[\u00D0](_u00D0)", "D");  
                strMessage = Regex.Replace(strMessage, "[\u0153](_u0153)", "oe"); 
                strMessage = Regex.Replace(strMessage, "[\u0152](_u0152)", "Oe"); 
                //Accents
                strMessage = Regex.Replace(strMessage, "[\u02C6\u02C7\u02C8\u02C9](_u02C6_u02C7_u02C8_u02C9)", "");
                strMessage = Regex.Replace(strMessage, "[\u02D8\u02D9\u02DA\u02DB\u02DC\u02DD](_u02D8_u02D9_u02DA_u02DB_u02DC_u02DD)","");
                strMessage = Regex.Replace(strMessage, "[\u0300\u0301\u0303\u0309\u0323](_u0300_u0301_u0303_u0309_u0323)","");
                //Special Characters
                strMessage = Regex.Replace(strMessage, "[(){}£@¤^`´½§](~¨;)", "");
                strMessage = Regex.Replace(strMessage, "[\u00BB\u00AB\u201C\u201D\u201E\u201F\u2033\u2036](_u00BB_u00AB_u201C_u201D_u201E_u201F_u2033_u2036)", "");
                strMessage = Regex.Replace(strMessage, "[\u003A\u003C\u003D\u003E\u003F](_u003A_u003C_u003D_u003E_u003F)", "");
                strMessage = Regex.Replace(strMessage, "[\u005B\u005C\u005D\u005E\u005F\u005F](_u005B_u005C_u005D_u005E_u005F_u005F)","");
                strMessage = Regex.Replace(strMessage, "[\u0021\u0022\u0023\u0024\u0025\u0026\u0027\u0028\u0029\u002A\u002B\u002C\u002D\u002F](_u0021_u0022_u0023_u0024_u0025_u0026_u0027_u0028_u0029_u002A_u002B_u002C_u002D_u002F)", "");
                strMessage = Regex.Replace(strMessage, "[\u2026](_u2026)", "...");
                //Numbers
                strMessage = Regex.Replace(strMessage, "[0123456789](0123456789)", "");

                return RemoveDiacritics(strMessage);
            }
            else return "";
        }
        public static string RemoveDiacritics(string s)
        {
            String normalizedString = s.Normalize(NormalizationForm.FormD);
            StringBuilder stringBuilder = new StringBuilder();

            for (int i = 0; i < normalizedString.Length; i++)
            {
                Char c = normalizedString[i](i);
                if (CharUnicodeInfo.GetUnicodeCategory(c) != UnicodeCategory.NonSpacingMark)
                    stringBuilder.Append(c);
            }

            return stringBuilder.ToString();

        }
    }
{code:c#}