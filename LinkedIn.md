    // Make this work:
    duplicate([1,2,3,4,5]);                 // Output: [1,2,3,4,5,1,2,3,4,5]
    revDuplicate([1,2,3,4,5]);              // Output: [1,2,3,4,5,5,4,3,2,1]

    function duplicate(nums){
        var outnums = nums.slice(0);
        for(var i = 0; i < nums.length; i ++){
            outnums.push(nums[i]);
        }
        return outnums;
    }

    function revDuplicate(nums){
        var outnums = nums.slice(0);
        for(var i = nums.length - 1; i >= 0; i ++){
            outnums.push(nums[i]);
        }
        return outnums;
    }


    /**
    *   Given this endorsements array, structure the data to result in the following
    */
    var endorsements = [
      { skill: 'javascript', user: 'Chad' },
      { skill: 'javascript', user: 'Bill' },
      { skill: 'css', user: 'Sue' },
      { skill: 'javascript', user: 'Sue' },
      { skill: 'css', user: 'Bill' },
      { skill: 'html', user: 'Sue' }
    ];
  
    // Result
    [
      { skill: 'javascript', user: [ 'Chad', 'Bill', 'Sue' ], count: 3 },
      { skill: 'css', user: [ 'Sue', 'Bill' ], count: 2 },
      { skill: 'html', user: [ 'Sue' ], count: 1 }
    ];



    function processEndorsement(endorse){

    var map= {};
    var result = [];
    for(var i = 0; i < endorse.length; i ++){
        if(typeof map[endorse[i].skill] === 'undefined' {
            map[endorse[i].skill] = {skill: endorse[i].skill, user: [], count: 0 };
            result.push(map[endorse[i].skill]);
            //result.push({skill: key, user: map.key, count: map.key.length });
        }
        //map[endorse[i].skill].push(map.endorse[i].user);
        map[endorse[i].skill].user.push(map.endorse[i].user);
        map[endorse[i].skill].count ++;
        
    }
    return result;
    /*
    var result = [];
    for(var key in map){
        result.push({skill: key, user: map.key, count: map.key.length });
    }
    return result;
    
    }