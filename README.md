# word-range
word range
class Solution(object):
    def wordBreak(self, s, wordDict):
        wordSet = set(wordDict)
        memo = {}

        def dfs(start):
            if start == len(s):
                return [""]
            if start in memo:
                return memo[start]
            res = []
            for end in range(start + 1, len(s) + 1):
                word = s[start:end]
                if word in wordSet:
                    for rest in dfs(end):
                        res.append(word if not rest else word + " " + rest)
            memo[start] = res
            return res

        return dfs(0)