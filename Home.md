## ref
- https://books.halfrost.com/leetcode/
- https://leetcode-cn.com/problems/add-two-numbers/solution/jian-dan-yi-dong-javacpythonjs-pei-yang-y2w6g/


## 1. 两数之和 
https://leetcode.com/problems/two-sum/

```go
func twoSum(nums []int, target int) []int {
    numIdxMap := make(map[int]int)
	for i, num := range nums {
		if j, ok := numIdxMap[target - num]; ok {
			return []int{i, j}
		}
		numIdxMap[num] = i
	}
	return nil
}
```



## 2. 两数相加

https://leetcode-cn.com/problems/add-two-numbers/

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func addTwoNumbers(l1 *ListNode, l2 *ListNode) *ListNode {
    var n1, n2 int
    var sum, digit int
    carry := 0
    dummy := &ListNode{}
    current := dummy

    for l1 != nil || l2 != nil || carry > 0 {
        n1, n2 = 0, 0
        if l1 != nil {
            n1 = l1.Val
            l1 = l1.Next
        } 
        if l2 != nil {
            n2 = l2.Val
            l2 = l2.Next
        }

        sum = n1 + n2 + carry
        digit = sum % 10
        carry = sum / 10

        current.Next = &ListNode{Val: digit}
        current = current.Next
    }

    return dummy.Next
}
```

## 【相似问题】989. 数组形式的整数加法

https://leetcode-cn.com/problems/add-to-array-form-of-integer/

```go
func addToArrayForm(num []int, k int) []int {
	var n1, n2, sum, digit int
	carry := 0

  result := make([]int, 0)
	i := len(num)-1
	for i >= 0 || k > 0 || carry > 0 {
		n1, n2 = 0, 0
		if i >= 0 {
			n1 = num[i]
			i--
		}

		if k > 0 {
			n2 = k % 10
			k /= 10
		}

		sum = n1 + n2 + carry
		digit = sum % 10
		carry = sum / 10
	
		result = append(result, digit)
	}

	return reverse(result)
}

func reverse(num []int) []int {
	result := make([]int, len(num))

	leftIdx, rightIdx := 0, len(num)-1
	for leftIdx <= rightIdx { // 判断条件需要=， 不然result里中间位置会没有赋值
		result[leftIdx], result[rightIdx] = num[rightIdx], num[leftIdx]
		leftIdx++
		rightIdx--
	}
	return result
}
```

## 3. 无重复字符的最长子串

https://leetcode-cn.com/problems/longest-substring-without-repeating-characters/

```go
func lengthOfLongestSubstring(s string) int {	
	if len(s) <= 1 {
		return len(s)
	}

	leftIdx := 0
	btyeIdxMap := make(map[rune]int, len(s))
	result := 1

	for rightIdx, char := range s {
		if idx, ok := btyeIdxMap[char]; ok && idx >= leftIdx {
			leftIdx = idx + 1
		}
		btyeIdxMap[char] = rightIdx // add || update
		result = max(result, rightIdx-leftIdx+1)
	}
	return result
}

func max(a int, b int) int {
	if a > b {
		return a
	}
	return b
}
```

## 其他

```go
func main() {
	s := "hello, 你好"
	fmt.Printf("s: %v; len(s): %v\n", s, len())	// hello, 你好
	fmt.Println([]byte(s))	// [104 101 108 108 111 44 32 228 189 160 229 165 189]
	fmt.Println([]rune(s))	// [104 101 108 108 111 44 32 20320 22909]
	
	for i, char := range s {
		fmt.Printf("s[i]'s type: %T\n", s[i]) // type: unit8 (byte): string底层通过btye数组实现
		fmt.Printf("char's type: %T\n", char) // type: int32 (rune)
		break
	}
}
```