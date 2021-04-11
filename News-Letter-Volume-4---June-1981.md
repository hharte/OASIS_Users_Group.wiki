```
*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=
From Fred Bellomy                                            9 June 1981
*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=

Hi Sports fans:

In between writing these blurbs I think of a million things I'd like to
talk about.  But, when the time comes to put it down, I'm speechless.
For one thing, Volume 3 was only finished a week or so ago.

This volume contains 14 games which include the worst so far (TACOS) and
one of the most interesting (SWARMS).  I think the international time
converter (TIME) is great (but then, I wrote it) and I know a lot of
folks are going to appreciate the household budget program, BUDGET.

Despite the fact that many of the press releases have started to appear,
I haven't gotten any new software contributions for a couple of weeks
now.  Come on you guys and gals; keep the exciting contributions coming.

Nothing new yet on the Bulletin Board System.  I'm trying to get a
separate dedicated computer to put it on.  The software hasn't arrived
as yet, but is ordered.  If you have any suggestions for special ways we
might use it when it is up and running, let me know.  I'm looking into
the possibilities for hooking up with one of the networks (ie TELENET or
TYMNET) to make it possible for you all to reach the OUG CBBS at low
cost.  I don't know how soon that will be possible, but its in the
thinking process.  If you have any information on how to make it happen,
get in touch with me.

I've included three blurbs from Phase One Systems (file type ARTICLE or
INFORMTN) that you might want to read sometime.

No newsletter contributions from any of you, so that's it.

Peace,

Fred Bellomy
P.O. Box 2400
Santa Barbara, CA 93120
(805) 965-0265

*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=
*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=
                                    ASK OASIS

          Chris Williams, one of Phase One Systems' technical support staff,
     has   extensive   first  hand   experience  in  quickly  isolating  and
     eliminating your trouble spots.

          In this  regular  column, Chris  will address your most frequently
     asked questions and highlight tips to let you work quicker and smarter.

          First Boot Blues

          Like any new  adventure, many users generate their first questions
     just after receiving their original disks and documentation.

          Chris reports that when anything is new to you, you frequently get
     carried away and want to get on-line before reading even the first page
     of instructions.

          Before doing  anything  else  with  OASIS,  Chris  recommends  the
     following procedure.

                   1. READ

                   Read everything you can concerning both the hardware
              and software.  If you do run into a question, you'll know
              where to look without wasting time.

                   2. Protect Your System Disk

                   Make sure  your  new disk  is write-protected before
              you boot up.  No use taking any chances.

                   3. Attach Peripherals

                   Your hardware  must   be  physically  and  logically
              mated.   OASIS provides  you with the "ATTACH" command to
              simplify  this task.   Printers, disk drives and consoles
              have  special  codes  which  are fully  documented in the
              reference  manual.  But  since you read that first thing,
              you already know that.

                   4. Backup
                   Resist the  urge  to  jump  in  and design  your new
              program to save the economy.  First use OASIS to format a
              blank  disk  with  the  intelligent INITDISK  command and
              options,then  make  a  back-up  copy of  the system disk.
              Label it clearly, with the copyright notice and any other
              pertinent information.

                   Now lock  your original  disk away for emergency use
              only.  Again, better safe than sorry.
1        In addition to  the in-depth reference manual, OASIS  HELP messages
         are provided for all major utilities.  It is possible, though, that
         you may run  into a unique, undocumented situation.   (No situation
         is fool-proof.)

              Undocumented Dilemmas

              For those  rare  occasions  when you  do have an unprecedented
         difficulty, Chris recommends an additional few steps that will save
         you time and aggravation.

              "Again, please  be sure  you've thoroughly researched all your
         software and  hardware documentation.  If you're still convinced of
         a problem,  write down the exact details of what transpired between
         you  and  the system.   Include the  commands,  error messages, and
         other outside activities which may be affecting the situation.

              "Have your serial  number and license information handy before
         you  call.   We   can  only  assist  you  after   considering  this
         prerequisite."

              Chris adds  that the  vast majority  of  your questions can be
         answered within the  manual, and that your first  inquiry should be
         made to your  system supplier.  If all else  fails, of course Phase
         One will always be available for your technical needs.

              If you  have  any special,  machine independent questions that
         you'd like  to share, feel free to drop Chris a line in care of the
         Software  Monitor.   If you've  found any special OASIS programming
         tips  of  your own,  just let  us know.  We'll offer a  year's free
         maintenance  and up-date  to any person who contributes interesting
         or particularly effective  tips that are published in  the Software
         Monitor.  Good luck!
                                       # # #
                                    ASK OASIS

          By Chris Williams, Phase One Systems

          Disk Compression Utility

          Many OASIS users  have recently asked Phase One Systems to provide
     a  disk  space  organization utility;  a program  to  "squeeze" out the
     unused spaces between  files, leaving a larger and  more useful area at
     the end of the disk.

          Because such a  utility would  be somewhat hazardous to use,  most
     sensible  users would  perform a  backup  or archive beforehand.  Since
     these  functions  will  ultimately perform  the compression desired, we
     suggest  this  as the  safest, most  reliable  method.  The recommended
     procedure is:  1) BACKUP or ARCHIVE the disk to be compressed; 2) then,
     onto a cleared  disk [INITDISK fd (CLEAR)], COPYFILE  or RESTORE all of
     the files.   The end  result will be a disk  with the same contents but
     with all files contiguous.

          Another question  that  often  arises  as users  acquire hard disk
     systems  concerns a  degradation in  speed of file lookups as  the disk
     directory becomes 70-80% full.

          The directory is accessed  with the same algorithms as  indexed or
     keyed files,  and  will  perform  similarly  to those  file  types when
     nearing  capacity.  Another  related point  is  that entries which have
     been deleted  from the file or directory, although they will be re-used
     when a new entry is made, have the same effect on access time as if the
     entry  were not  deleted.   The  solution?   Be  sure to  use  the disk
     compression  procedure  described  above with  the addition of insuring
     that  the disk  has  the  largest  directory  size possible.   The  new
     directory created by these procedures will optimize file access time.

          Single Density Diskettes

          On the  other hand,  many floppy  disk  users have been requesting
     information    regarding    changing    between   double-density    and
     single-density systems.

          To format  an  8" disk  as single  density,  simply use the SECTOR
     option of the INITDISK command and specify that there is to be thirteen
     sectors per track.  For example: INITDISK A (SECTOR 13.

          MACRO Assembler Users

          Programmers using  the OASIS  MACRO assembler sometimes wonder how
     to determine which disk will receive the output from the object file.

          Specifically, the  MACRO  assembler  always erases  all OBJECT and
     LISTING files  that it  finds with the same file  name as it assembles.
     After the  program is assembled and the option NOOBJ was not specified,
     then  an  object file  is created  and placed on the disk:  1) that was
     specified with  the OBJ=  option; or 2) where it  found the last object
     file; or 3) on the same disk as the source program.
1         Release 5.5 Considerations

          There are two  points that that should be made about the new OASIS
     5.5 release.

          First, due to  space considerations, three files have been omitted
     from   all  copies   of  the   multi-user   OASIS.   These  files  are:
     SYSTEM.EXEC2, SYSTEM.EXEC3, and SYSTEM.EXEC4.  After you configure your
     own system disk  with more space available on  it than the distribution
     copy, you  should reinstate these files as they are necessary for users
     2, 3,  and 4 to execute EXEC language programs.  (Refer to the "Systems
     Files appendix of the OASIS System Reference Manual.)

          The second point  concerns the Print SPOOLER.  As indicated in the
     manual, the  SPOOLER uses the disk for storage of reports waiting to be
     printed.   The  disk that  is used  is the one which contains  the file
     SYSTEM.SPOOLQUE.  It  is probably best for floppy disk users to put the
     SYSTEM.SPOOLQUE file  on a  disk by itself.  Do not  let the SPOOL disk
     become too full  as the SPOOLER is very  unforgiving with a "DISK FULL"
     condition.

                                       # # #
```





```
                    INFORMATION FOR PROSPECTIVE OASIS DEALERS

     I. DISCOUNTS

          OASIS Dealer  discounts  start  immediately after  purchasing your
          first system  at retail cost.  Subsequent orders are discounted as
          follows:

                   Orders per month            Discount Rate
                    1-9                           30%
                    10-19                         40%
                    20 and above                  50%

          Discounts  apply  to any  and all  of  your purchases of operating
          systems,  options,  documentation, and  available languages.  Only
          upgrades  and COBOL  Run-time modules  are not provided to you  at
          these discount rates.

     II. WARRANTY

          OASIS is warrantied  for defects of manufacture for a period of 90
          days.  Phase  One Systems  will provide, at its discretion,  a new
          operating  system  or  appropriate  repair  instructions  for  all
          systems sold  by  Phase  One  Systems  or its  authorized  agents.
          Upgrades  are  provided  upon  request  to  all  warrantied, fully
          licensed users at a nominal charge to cover media and handling.

          Phase One   Systems,   Inc.   makes   no  claims  and  assumes  no
          responsibility  for the  performance or  fitness  of OASIS and its
          options for any specific application.

     III. PAYMENT PROCEDURE

          To insure you of prompt service, all purchases are considered on a
          pay-in-advance  or  guaranteed  basis only.   You may  use  COD or
          credit card transactions for all your purchases.

     IV. DELIVERY

          In accordance  with state  and Federal statutes, Phase One Systems
          cannot under  any circumstances guarantee exact delivery dates for
          any purchases.

          Every effort will  be made to process your orders within two weeks
          of its  receipt.  Delivery lead times may vary depending upon your
          hardware requirements and unforeseen circumstances.

     V. DEALER RESPONSIBILITY

          In exchange for services and consideration rendered, OASIS dealers
          are  expected  to maintain  the Phase  One  Systems reputation for
          quality and support.

          In accordance  with generally  accepted business practice, Licence
          Agreement processing,  initial end-user implementation assistance,
1         and  on-going  technical support  are required and encouraged.  Of
          course, Phase One  Systems will always be available  for resolving
          unique and otherwise diverse questions.

     VI. PHASE ONE SYSTEMS DEALER SUPPORT

          In addition to being available for special circumstances, Phase One
          Systems provides authorized dealers with:
               a) various occasional incentive packages
               b) promotional consideration in the form of providing software
                   and direct dealer directories to qualified inquires
               c) technical application notes
               d) a quarterly newsletter
               e) discounts to special training classes in all aspects of
                  OASIS
