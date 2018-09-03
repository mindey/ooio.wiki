```yaml
aliases:
  en:
    - doctor
  lt:
    - gydytojas
  cn:
    - 医生
  ja:
    - 医師
descriptions:
    en: someone who treats diseases.
```
## castleconnolly.com
```yaml
ClinicalInterests: {'*': '_:clinical-interests#string'}          
DegreeName: {'*': '_:education-degree#string'}                                                     
DoctorID: {'*': '_:doctor-id#integer'}           
FirstName: {'*': '_:first-name#string'}          
Gender: {'*': '_:gender#string'}                 
HasImage: {'*': '_:has-image#boolean'}           
LastName: {'*': '_:last-name#string'}            
MiddleName: {'*': '_:middle-name#string'}        
PersonalInterestHobbies: {'*': '_:personal-interest-and-hobbies#string'}                                                           
PrimaryContact:                                  
  '*': _:primary-contact#object                  
  AccessCode: {'*': '_:access-code#integer'}     
  AreaCode: {'*': '_:area-code#integer'}                                                           
  CityCode: {'*': '_:city-code#integer'}         
  ContactNumber: {'*': '_:phone-number#string'}                  
  CountryCode: {'*': '_:country-code#integer'}                   
  EmailAddress: {'*': '_:email#string'}                          
  FormattedNumber: {'*': '_:formatted-phone-number#string'}      
  Type: {'*': '_:contact-type#string'}                           
PrimaryOffice:                  
  '*': _:primary-office#object  
  Address:                      
    '*': _:address#object       
    Address1: {'*': '_:address#string'}                          
    Address2: {'*': '_:address-row-2#string'}                    
    City: {'*': '_:city-name#string'}                            
    Country: {'*': '_:country-name#string'}                      
    Distance: {'*': '_:distance#float'}                          
    DistanceType: {'*': '_:distance-measure#string'}             
    Latitude: {'*': '_:latitude#float'}                          
    Longitude: {'*': '_:longitude#float'}
    PostalCode: {'*': '_:postal-code#integer'}
    StateProvince: {'*': '_:state-province#integer'}
  Contacts:
  - '*': _:contact#object
    AccessCode: {'*': '_:access-code#integer'}
    AreaCode: {'*': '_:area-code#integer'}
    CityCode: {'*': '_:city-code#integer'}
    ContactNumber: {'*': '_:phone-number#string'}
    CountryCode: {'*': '_:country-code#integer'}
    EmailAddress: {'*': '_:email#string'}
    FormattedNumber: {'*': '_:formatted-phone-number#string'}
    Type: {'*': '_:contact-type#string'}
  Hours: {'*': '_:office-open-hours#string'}
  PracticeName: {'*': '_:doctor-office-speciality#string'}
ProfessionalInterestHonors: {'*': '_:professional-interests-and-honors#string'}
Specialties: {'*': '_:specialities#string'}
Title: {'*': '_:title#string'}
Website: {'*': '_:website#url'}
```