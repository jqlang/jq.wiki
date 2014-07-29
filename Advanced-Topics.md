##  PRELIMINARY DRAFT ##

### Inner Functions ###

jq supports inner functions, which are sometimes called subfunctions.  Since they are invisible outside the defining function, they are useful as helper functions.  They can be helpful, for example, when for reasons of efficiency, a function is needed that makes very specific assumptions about its input or arguments.

####Example####
Here is an example from jq's builtins:

    def range(init; upto; by):
      def _range:
        if (by > 0 and . < upto) or (by < 0 and . > upto) then ., ((.+by)|_range)
        else .
        end;
      if by == 0 then init
        else init|_range
        end
        | select((by > 0 and . < upto) or (by < 0 and . > upto)) ;

#### Notes####
* The inner function definition(s) must be placed ahead of the body of the main function.
* Inner functions may themselves contain inner functions.
* The outer function parameters are visible to the inner functions.
* Shadowing of variables takes place.